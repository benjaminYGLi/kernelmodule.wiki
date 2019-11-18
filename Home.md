Welcome to the kernelmodule wiki!

== Kernel Module Build for MSM-3.18 ==
=== Prepare MSM-3.18 kernel objects ===
<pre>
 make O=out ARCH=arm64 CROSS_COMPILE=~/Work/a1_mcs_release0120/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9/bin/aarch64-linux-android- msmcortex_defconfig
 make O=out ARCH=arm64 CROSS_COMPILE=~/Work/a1_mcs_release0120/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9/bin/aarch64-linux-android- -j4
</pre>

<pre>
 Then the kernel objects are available at out folder;
</pre>

=== Prepare files for kernel modules build ===
<pre>
benjaminli@benjaminli-OptiPlex-9020:~/Work/opensrc/kernelmodule$ ls -al pepper_rcu
总用量 80
drwxrwxr-x  6 benjaminli benjaminli  4096 Nov 18 13:47 .
drwxrwxr-x 10 benjaminli benjaminli  4096 Nov 18 13:49 ..
drwxrwxr-x 31 benjaminli benjaminli  4096 Nov 18 13:47 arch
drwxrwxr-x 28 benjaminli benjaminli  4096 Nov 18 13:47 include
-rw-rw-r--  1 benjaminli benjaminli 54919 Nov 18 13:38 Makefile
drwxrwxr-x  5 benjaminli benjaminli  4096 Nov 18 13:44 out
drwxrwxr-x 13 benjaminli benjaminli  4096 Nov 18 13:47 scripts
benjaminli@benjaminli-OptiPlex-9020:~/Work/opensrc/kernelmodule$ ls -al pepper_rcu/out/
总用量 644
drwxrwxr-x 5 benjaminli benjaminli   4096 Nov 18 13:44 .
drwxrwxr-x 6 benjaminli benjaminli   4096 Nov 18 13:47 ..
drwxrwxr-x 4 benjaminli benjaminli   4096 Nov 18 13:35 arch
-rw-rw-r-- 1 benjaminli benjaminli 124288 Nov 18 13:40 .config
drwxrwxr-x 4 benjaminli benjaminli   4096 Nov 18 13:36 include
-rw-rw-r-- 1 benjaminli benjaminli    565 Nov 18 13:36 Makefile
-rw-rw-r-- 1 benjaminli benjaminli 499615 Nov 18 13:43 Module.symvers
drwxrwxr-x 8 benjaminli benjaminli   4096 Nov 18 13:44 scripts
-rw-rw-r-- 1 benjaminli benjaminli   3268 Nov 18 13:44 signing_key.priv
-rw-rw-r-- 1 benjaminli benjaminli   1446 Nov 18 13:43 signing_key.x509
benjaminli@benjaminli-OptiPlex-9020:~/Work/opensrc/kernelmodule$ 
</pre>

<pre>
The arch/include/Makefile/scripts are copied from MSM-3.18 src folder;
The contents in the out folders are copied from MSM-3.18 out folder;

pepper_rcu folder is the smallest build environment for MSM-3.18 kernel modules;
</pre>

=== Prepare Makefile ===
<pre>
obj-m += hello.o

OBJECTS = hello.o
# compiler dir
AOSP_PATH = ~/Work/a1_mcs_release0120
ROOTDIR = $(AOSP_PATH)/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9
KDIR = ~/Work/opensrc/kernelmodule/pepper_rcu/out
CC_PREFIX = $(ROOTDIR)/bin/aarch64-linux-android-

MAKE_ENV = ARCH=arm64 CROSS_COMPILE=$(CC_PREFIX)
DEV = cloudminds
DIR = $(PWD)/out/$(DEV)

EXTRA_CFLAGS += -D__ANDROID__

CONFIG_MODULE_SIG_HASH = sha512
MODSECKEY = $(KDIR)/signing_key.priv
MODPUBKEY = $(KDIR)/signing_key.x509

ifneq ($(KERNELREKEASE),)
obj-m += $(TARGET).o
$(TARGET)-objs := $(OBJECTS)
else
all:
	make -C ${KDIR} M=$(PWD) $(MAKE_ENV) modules
sign:
	perl $(KDIR)/scripts/sign-file $(CONFIG_MODULE_SIG_HASH) $(MODSECKEY) $(MODPUBKEY) hello.ko
clean:
	rm -rf .*.cmd $(OBJECTS) *.mod.c *.mod* modules.order Module.symvers version.tmp $(TARGET).o $(TARGET).ko
endif
</pre>

<pre>
make all
make sign
make clean
</pre>
