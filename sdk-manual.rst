|

.. image:: images/simaai_logo.png
     :align: center

|

###################################################
SiMa.ai *eLxr* Software Development Kit(SDK) Manual
###################################################

|

.. epigraph:: This is a user-guide on SiMa.ai *eLxr* Board Support Package(BSP)

|

*********************
About *eLxr* Project
*********************

|

.. tip::  The *eLxr* project is a community-driven effort dedicated to broadening access to cutting-edge technologies for both enthusiasts and enterprise users seeking reliable and innovative solutions that scale from edge to cloud. The project produces and maintains an open source, enterprise-grade Debian-derivative distribution called eLxr that is easy for users to adopt and that fully honors the open source philosophy.

    The *eLxr* project’s mission is centered on accessibility, innovation, and maintaining the integrity of open source software. Making these advancements in an enterprise-grade Debian-derivative ensures that users benefit from a freely available Linux distribution.

    By emphasizing ease of adoption alongside open source principles, eLxr aims to attract a broad range of users and contributors who value both innovation and community-driven development, fostering collaboration and transparency and the spread of new technologies.

    The *eLxr* project is establishing a robust strategy for building on Debian’s ecosystem while also contributing back to it. Because “Debian citizens” contribute eLxr innovations and improvements upstream, they are actively participating in the community’s development activities. This approach not only enhances eLxr’s own distribution but also strengthens Debian by expanding its feature set and improving its overall quality.

    The ability to release technologies at various stages of Debian’s development lifecycle and to introduce innovative new content not yet available in Debian highlights eLxr’s agility and responsiveness to emerging needs. Moreover, the commitment to sustainability ensures that contributions made by eLxr members remain accessible and beneficial to the broader Debian community over the long term.[2]

|
|

***********
Terminology
***********
|

**MLSoC**: *Machine Learning System-on-Chip*

**SDK**: *Software Development Kit*

**BSP**: *Board Support Package*

**docker**: *A linux container* [3]

**platform**: *SiMa.ai MLSoC Name*

.. tip::
    * modalix
    


|
|

************
Assumptions
************
|

This manual assumes that **Ubuntu-22.04** host build machine is used and user is familiar with the basic Linux commands and environment.

The examples shown in this manual are using **modalix** platform.

Furthermore, at the time of artifacts installation, it is assumed that,

* User has a SiMa.ai platform booted with an *eLxr* image and has root access
* The platform board is accessible from the Docker to copy the artifacts over
* The platform is booted with eMMC which is enumerated as mmcblk0 on Linux

|
|

*********************
SiMa.ai *eLxr* SDK
*********************
|


The *eLxr* build system is extended to build SiMa.ai Debian packages and images for SiMa.ai MLSoCs.

An SDK(a.k.a BSP) is provided for customers to build their software and install them on SiMa.ai MLSoC.

|

SDK Docker
""""""""""
|

Along with this manual, SiMa.ai SDK Dockerfile is provided to create the SDK docker container.

SDK docker contains all the toolchains/headers/libraries etc. needed to build the software for the SiMa.ai platform.

|

Building SDK Docker (on Host Machine)
"""""""""""""""""""""""""""""""""""""

|

Prerequisite
============
|

- Install the docker engine on the host build machine[4]

- Install qemu-user-static package
    - ``sudo apt install qemu-user-static``

|

Build Docker Image (on Host Machine)
====================================
|

- Build sdk docker image for the SiMa.ai platform(e.g. modalix)
    - ``docker build -t modalix-sdk --file Dockerfile.modalix .``

.. tip::
   A comma separated package list can be provided to install in the **sysroot** during docker build e.g.

   * ``docker build --build-arg SDK_PKG_LIST=libzix-dev,vxi-dev -t modalix-sdk --file Dockerfile.modalix .``

|

  .. code-block:: javascript

    $ docker image list
    REPOSITORY    TAG       IMAGE ID       CREATED       SIZE
    modalix-sdk   latest    5b692872f17f   3 hours ago   6.85GB

|

Launching SDK Docker
""""""""""""""""""""
|

- ``docker run -it --privileged -v $(pwd):/data -w /data -v /dev:/dev --pid=host modalix-sdk``

.. tip::
   * The sysroot is setup under ``/opt/toolchain/aarch64/<platform>`` directory

   * Though the build environment is automatically set at the docker launch, it can also be set manually e.g.
        * ``source /opt/bin/simaai-init-build-env <platform>``

   * Launch Docker from a directory where you have write permissions for e.g., /var/tmp or $HOME/tmp
   
|

|

.. warning::
   All commands in this manual are for **non-secure-boot** boards only. They are **not** for secure boot.
   Do not copy the resulting ``fip.bin``, ``fitImage`` or other artifacts to a secure-boot board.

|

**************************
Build Software (in Docker)
**************************
|

Linux Kernel
""""""""""""
|

Fetching kernel source
======================
|

- ``git clone https://github.com/SiMa-ai/simaai-linux.git /data/simaai-linux && cd /data/simaai-linux``

|

Configuring kernel
======================
|

- ``make ARCH=arm64 <platform-defconfig>``

.. tip::
   * platform-defconfig
       * simaai_modalix_defconfig

      
   * navigate to the simaai-linux directory to run the make command
       

.. code-block:: javascript

   root@83a273303643:/data/simaai-linux# make ARCH=arm64 simaai_modalix_defconfig
   ...
   ...
   #
   # configuration written to .config
   #

|

Building Kernel
======================
|

- ``make all -j8 ARCH=arm64 LOCALVERSION="-modalix" DTC_FLAGS=-@``
- ``sh scripts/sima/make-kernel-fit.sh --image arch/arm64/boot/Image --out fitImage --load 0x1075000000``

.. tip::
   * kernel image: ``fitImage``
   * device tree: ``arch/arm64/boot/dts/simaai/*.dtb``
   * this ``fitImage`` is unsigned; it is for non-secure-boot images only, not for secure boot

.. code-block:: javascript

   Example:
   root@83a273303643:/data/simaai-linux# make all -j8 ARCH=arm64 LOCALVERSION="-modalix" DTC_FLAGS=-@
   ...
   ...
   NM      System.map
   SORTTAB vmlinux
   OBJCOPY arch/arm64/boot/Image
   GZIP    arch/arm64/boot/Image.gz

   root@83a273303643:/data/simaai-linux# sh scripts/sima/make-kernel-fit.sh \
       --image arch/arm64/boot/Image \
       --out fitImage \
       --load 0x1075000000
   ...
   ...
   FIT description: SiMa Modalix kernel FIT
   ...
   ...
   Configuration 0 (conf)
    Description:  Linux kernel
    Kernel:       kernel

|

Overlay Device tree (Optional)
""""""""""""""""""""""""""""""
|

- Create the device tree overlay file(dtso)

- Build the overlay devicetree blob(dtbo)
  - dtc -@ -I dts -O dtb -o <dtbo-name> <dtso-name>

.. code-block:: javascript

   root@83a273303643:/data# dtc -@ -I dts -O dtb -o imx415.dtbo imx415.dtso

|

U-boot
"""""""
|

Fetching u-boot source
======================
|

- ``git clone https://github.com/SiMa-ai/sima-ai-uboot.git /data/sima-ai-uboot && cd /data/sima-ai-uboot``

|

Configuring u-boot
===================
|

- ``make ARCH=arm64 <platform-defconfig>``

.. tip::
   - platform-defconfig
       * simaai_modalix_debug_defconfig

.. code-block:: javascript

   root@83a273303643:/data/sima-ai-uboot# make ARCH=arm64 simaai_modalix_debug_defconfig
   ...
   ...
   #
   # configuration written to .config
   #

|

Building u-boot
================
|

- ``make all u-boot-initial-env V=1``

.. tip::
   * u-boot image: ``u-boot.bin``

.. code-block:: javascript

   root@83a273303643:/data/sima-ai-uboot# make all u-boot-initial-env V=1
   ...
   ...
   make -f ./scripts/Makefile.build obj=tools ./tools/printinitialenv
   cc -Wp,-MD,tools/.printinitialenv.d -Wall -Wstrict-prototypes -O2 -fomit-frame-pointer   -
   std=gnu11   -DCONFIG_FIT_SIGNATURE -DCONFIG_FIT_SIGNATURE_MAX_SIZE=0xffffffff -
   DCONFIG_FIT_CIPHER -include ./include/compiler.h -idirafterinclude -
   idirafter./arch/arm/include -idirafter./dts/upstream/include -I./scripts/dtc/libfdt -
   I./tools -DUSE_HOSTCC -D__KERNEL_STRICT_NAMES -D_GNU_SOURCE    -o tools/printinitialenv
   tools/printinitialenv.c
  ./tools/printinitialenv | sed -e '/^\s*$/d' | sort -t '=' -k 1,1 -s -o u-boot-initial-env

|

Fetching atf
============
|

- ``git clone https://github.com/SiMa-ai/soc-simaai-atf.git /data/soc-simaai-atf && cd /data/soc-simaai-atf``
- ``git clone https://github.com/Mbed-TLS/mbedtls.git mbedtls``
- ``git -C mbedtls checkout 72718dd87e087215ce9155a826ee5a66cfbe9631`` (mbedTLS v3.4.1, the version TF-A 2.10 requires)

|

Building atf
============
|

- ``make CFLAGS="-Wno-error -fno-stack-protector" PLAT=modalix SPD=opteed TRUSTED_BOARD_BOOT=1 GENERATE_COT=1 MBEDTLS_DIR=mbedtls KEY_ALG=ecdsa KEY_SIZE=384 HASH_ALG=sha256 BL32=bl32/optee/prebuilt/modalix/tee-header_v2.bin BL32_EXTRA1=bl32/optee/prebuilt/modalix/tee-pager_v2.bin BL32_EXTRA2=bl32/optee/prebuilt/modalix/tee-pageable_v2.bin BL33=/data/sima-ai-uboot/u-boot.bin bl1 bl2 bl31 fip``

.. tip::
   * ``BL33`` must be the ``u-boot.bin`` built in the previous step
   * atf image: ``soc-simaai-atf/build/modalix/release/fip.bin``

.. code-block:: javascript

   root@83a273303643:/data/soc-simaai-atf# make CFLAGS="-Wno-error -fno-stack-protector" PLAT=modalix SPD=opteed \
       TRUSTED_BOARD_BOOT=1 GENERATE_COT=1 MBEDTLS_DIR=mbedtls KEY_ALG=ecdsa KEY_SIZE=384 HASH_ALG=sha256 \
       BL32=bl32/optee/prebuilt/modalix/tee-header_v2.bin \
       BL32_EXTRA1=bl32/optee/prebuilt/modalix/tee-pager_v2.bin \
       BL32_EXTRA2=bl32/optee/prebuilt/modalix/tee-pageable_v2.bin \
       BL33=/data/sima-ai-uboot/u-boot.bin bl1 bl2 bl31 fip
   ...
   ...
   Built /data/soc-simaai-atf/build/modalix/release/bl31.bin successfully
   ...
   Built certificates successfully
   ...
   Trusted Boot Firmware BL2: offset=0x268, size=0x115D1, cmdline="--tb-fw"
   ...
   Built /data/soc-simaai-atf/build/modalix/release/fip.bin successfully

.. note::
   These steps build ``fip.bin`` and ``fitImage`` for **non-secure-boot** images only
   (``troot-modalix``, the ``palette`` image).

   * ``ROT_KEY`` is not needed. Without it, each build signs the certificate chain with a new temporary key,
     which is not saved. On a non-secure board any key works, because tRoot does not anchor the certificate chain.
   * To use the same key for every build, create it once with
     ``openssl ecparam -name secp384r1 -genkey -noout -out /data/rot_key.pem`` and add
     ``ROT_KEY=/data/rot_key.pem`` to the ``make`` command.

.. warning::
   A wrong ``fip.bin`` can stop the board from booting. The only recovery is the A/B mechanism: ``fip.bin`` is stored
   per slot, so replace it only on the running slot and leave the other slot untouched. If the board fails to boot
   repeatedly, tRoot's boot watchdog switches to the other slot, which still has its previous ``fip.bin``.

   This works only if the other slot is populated with a working image. Check it before replacing ``fip.bin`` with
   ``simaai-ab-info``.

|

******************
Install Artifacts
******************
|

List of artifacts

In the docker:

* ATF firmware image (``fip.bin``, with U-boot as BL33)
* Linux Kernel FIT Image (``fitImage``)
* Linux Device Trees
* Linux Device Tree Overlays
* Linux Kernel Modules

On the Modalix board:

.. tip::
   eMMC layout:

   * ``mmcblk0p1`` : ``boot.A`` (vfat, 256M)
   * ``mmcblk0p2`` : ``boot.B`` (vfat, 256M)
   * ``mmcblk0p3`` : LVM (rootfs is mapped from it by device-mapper, plus the ``/data`` volume)

   Boot artifacts (``fip.bin``, ``fitImage``, device trees and overlays) are copied to ``/boot/`` of the running slot.

|

Copying ATF firmware (u-boot)
"""""""""""""""""""""""""""""
|

U-boot is part of ``fip.bin`` (it is the BL33 image), so copying ``u-boot.bin`` alone has no effect.
Copy the ``fip.bin`` built in the *Building atf* step.

* Remount ``/boot`` read-write on the board. It is mounted read-only, so every copy to ``/boot/`` in the sections below fails with ``Read-only file system`` until this is done. Do this once before the first copy; *Post Install* puts it back to read-only.

.. code-block:: bash

   root@modalix:~# mount -o remount,rw /boot

* Secure copy ``fip.bin`` onto the board from docker

.. code-block:: javascript

   root@83a273303643:/data# scp /data/soc-simaai-atf/build/modalix/release/fip.bin root@192.168.90.139:/boot/
   root@192.168.90.139's password:
   fip.bin


|

Copying Kernel
""""""""""""""
|

.. tip::
   To get the ip address of the modalix board:
    * hostname -I
    
    * ip route get 1.1.1.1
    
    You will need root access to copy files to the board
   
|

Linux Kernel
===============
|

* copy new kernel image to /boot/

.. code-block:: javascript

   root@83a273303643:/data# scp /data/simaai-linux/fitImage root@192.168.90.139:/boot/
   root@192.168.90.139's password: 
   fitImage

|

Device trees
============
|

* copy kernel device trees to /boot/

.. code-block:: javascript

   root@83a273303643:/data# scp /data/simaai-linux/arch/arm64/boot/dts/simaai/modalix*.dtb root@192.168.90.139:/boot/
   root@192.168.90.139's password: 
   modalix-dvt.dtb                                                       100%  110KB     1.6MB/s   00:00    
   modalix-hhhl.dtb                                                      100%  110KB   4.1MB/s   00:00    
   modalix-som.dtb                                                       100%  108KB   3.2MB/s   00:00    
   modalix-vdk.dtb                                                       100%  108KB   3.6MB/s   00:00    


|

Device Tree Overlays
====================
|

* copy kernel device tree overlays to /boot/

.. code-block:: javascript

   root@83a273303643:/data# scp /data/imx415.dtbo root@192.168.90.139:/boot/
   root@192.168.90.139's password: 
   imx415.dtbo                                                        100%  895    41.9KB/s   00:00

|

Kernel Modules
===============
|

* copy required kernel modules to their respective rootfs partition's modules directory(/lib/modules/<*kernel version string*>/kernel/..)
* ``uname -a`` command shows the kernel version string

.. code-block:: javascript

   root@83a273303643:/data# scp /data/simaai-linux/drivers/net/phy/marvell10g.ko root@192.168.90.139:/lib/modules/6.18.3-modalix/kernel/drivers/net/phy/
   root@192.168.90.139's password: 
   marvell10g.ko                                                         100%   24KB 722.7KB/s   00:00 

|

Post Install
""""""""""""""
|

* depmod -a <*kernel version string*>
* sync && mount -o remount,ro /boot
* reboot

.. code-block:: bash

   root@modalix:~# depmod -a 6.18.3-modalix
   root@modalix:~# sync && mount -o remount,ro /boot
   root@modalix:~# reboot

* If new overlays are added
    * break into uboot prompt and add the new overlays in *dtbos* variable and save the environment
    * boot the platform

.. code-block:: bash

   Hit any key to stop autoboot:  0
   sima$ env set dtbos $dtbos imx415.dtbo
   sima$ saveenv
   Saving Environment to FAT... OK
   sima$ boot

|

|

******************
References
******************
|

[1]: https://elxr.org/about

[2]: https://www.windriver.com/blog/Introducing-eLxr

[3]: https://www.docker.com/

[4]: https://docs.docker.com/engine/install/ubuntu/
