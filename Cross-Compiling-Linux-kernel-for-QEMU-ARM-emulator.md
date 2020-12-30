# Cross Compiling Linux kernel for QEMU ARM emulator
## 1. Install host environment
Yêu cầu: Ubuntu 14.04LTS or higher
```
$ sudo apt-get install libncurses5-dev flex bison
```
Cài đặt toolchains cho ARM
Tải toolchains ở đây, https://elinux.org/ARMCompilers
```
$ cd /opt/toolchains/
$ sudo wget https://sourcery.mentor.com/GNUToolchain/package12774/public/arm-none-eabi/arm-2014.05-28-arm-none-eabi-i686-pc-linux-gnu.tar.bz2
$ sudo wget https://sourcery.mentor.com/GNUToolchain/package12813/public/arm-none-linux-gnueabi/arm-2014.05-29-arm-none-linux-gnueabi-i686-pc-linux-gnu.tar.bz2
$ sudo tar -xvf arm-2014.05-28-arm-none-eabi-i686-pc-linux-gnu.tar.bz2
$ sudo tar -xvf arm-2014.05-29-arm-none-linux-gnueabi-i686-pc-linux-gnu.tar.bz2
$ vi ~/.bashrc
export PATH=/opt/toolchains/arm-2014.05/bin/:$PATH\
$ source ~/.bashrc
```
Nếu như chúng ta gõ lênh và kết quả hiện ra như sau thì toolchain cho ARM đã được cài <br>
$ arm-none-linux-gnueabi-gcc <br>
arm-none-linux-gnueabi-gcc: fatal error: no input files
```
$ sudo apt-get install qemu qemu-system-arm
$ qemu-system-arm -M versatilepb -nographic -m 128
```
Nếu như xuất hiện một cửa sổ window sau đó rồi tắt thì chứng tỏ tham số đã hoạt động bình thường

Chúng ta có thể kiểm tra được qemu hỗ trợ những loại CPU cũng như machines bằng lệnh sau
```
$ qemu-system-arm -cpu help
$ qemu-system-arm -machine help
```

## 2. Compiling Linux from Source for ARM architecture
Tải source code của kernel trên trang chủ kernel.org
```
$ wget https://cdn.kernel.org/pub/linux/kernel/v5.x/linux-5.10.2.tar.xz
$ tar -xvf linux-5.10.2.tar.xz
$ cd linux-5.10.2
```
Tập lệnh sau để bảo với kernel rằng chúng ra đang biên dịch nhân linux cho thiết bị/ target device là ARM Versatile Board, được hỗ trợ bởi QEMU ARM emulator (https://www.qemu.org/docs/master/system/arm/versatile.html)
```
$ make ARCH=arm versatile_defconfig
```
Ngoài ra nếu chúng ta muốn tùy biến nhân linux thì sử dụng lênh menuconfig, sử dụng "/" để tìm kiếm configure, sử dụng dấu cách để chọn biên dịch vào nhân kernel hay biên dịch dưới dạng kernel module
```
$ make ARCH=arm menuconfig 
```
Cuối cùng ta dùng lệnh sau để biên dịch nhân kernel thành ảnh zImage.
```
$ make ARCH=arm CROSS_COMPILE=arm-none-linux-gnueabi- all
```
Chúng ta sẽ được kết quả như sau là ảnh kernel-5.10.2 đã được cross compile cho ARM target A9 là zImage 
```
  ...
  LD      arch/arm/boot/compressed/vmlinux
  OBJCOPY arch/arm/boot/zImage
  Kernel: arch/arm/boot/zImage is ready
  ...

[11:57 PM]vanquyen@vanquyen-linux~/workspace/study/qemu/linux-5.10.2
$ ls -al arch/arm/boot/zImage
-rwxr-x--- 1 vanquyen users 4823280 Dec 25 23:56 arch/arm/boot/zImage
```
## 3. Compiling BusyBox from source for ARM architecture
$ wget https://busybox.net/downloads/busybox-1.32.0.tar.bz2
$ tar xjvf busybox-1.32.0.tar.bz2
$ cd busybox-1.32.0
$ export ARCH=arm
$ export CROSS_COMPILE=arm-none-linux-gnueabi-
$ make defconfig && make -j 4 install

Khi qúa trình biên dịch kết thúc, chúng ta có kết quả nằm ở thư mục _install như sau:
```
--------------------------------------------------
You will probably need to make your busybox binary
setuid root to ensure all configured applets will
work properly.
--------------------------------------------------

[12:02 AM]vanquyen@vanquyen-linux~/workspace/study/qemu/busybox-1.32.0 <br>
$ tree -L 1 ./_install/ 
./_install/ 
tqq bin 
tqq linuxrc -> bin/busybox
tqq sbin 
mqq usr 

3 directories, 1 file
```
Thư mục _install chứa cấu trúc của một files hệ thống gốc (linux rootfs) mà sẽ được kernel mount vào /

Nhưng rootfs được tạo ra bởi Busybox là chưa đủ, chúng ta càn tạo ra thêm một số file đặc biệt để kernel có thể hiểu được và mount nó vào /. Tại sao lại như vậy, chúng ta có thể xem xét hàm main của kernel như sau
```
Code từ kernel/init/main.c:1391
if (!try_to_run_init_process("/sbin/init") ||
!try_to_run_init_process("/etc/init") ||
!try_to_run_init_process("/bin/init") ||
!try_to_run_init_process("/bin/sh"))
```

Chúng ta tạo thêm một số folder cho rootfs như sau:
$ cd _install  && mkdir proc sys dev etc etc/init.d

Tạo file etc/init.d/rcS như sau:
```
#!/bin/sh
mount -t proc none /proc
mount -t sysfs none /sys
/sbin/mdev -s
```
$ chmod +x etc/init.d/rcS
```
[12:25 AM]vanquyen@vanquyen-linux~/workspace/study/qemu/busybox-1.32.0/_install
$ ls -al
total 36
drwxr-x---  9 vanquyen users 4096 Dec 26 00:19 .
drwxr-x--- 36 vanquyen users 4096 Dec 26 00:02 ..
drwxr-x---  2 vanquyen users 4096 Dec 26 00:02 bin
drwxr-x---  2 vanquyen users 4096 Dec 26 00:19 dev
drwxr-x---  3 vanquyen users 4096 Dec 26 00:19 etc
lrwxrwxrwx  1 vanquyen users   11 Dec 26 00:02 linuxrc -> bin/busybox
drwxr-x---  2 vanquyen users 4096 Dec 26 00:19 proc
drwxr-x---  2 vanquyen users 4096 Dec 26 00:02 sbin
drwxr-x---  2 vanquyen users 4096 Dec 26 00:19 sys
drwxr-x---  4 vanquyen users 4096 Dec 26 00:02 usr
```
Cuối cùng nén thư mục _install thành ảnh rootfs bằng cpio tool
$ find . | cpio -o --format=newc > ../rootfs.img

## 4. Running Linux with BusyBox on Linux for ARM on QEMU
Start QEMU for ARM using our custom, Kernel and BusyBox.
```
[12:30 AM]vanquyen@vanquyen-linux~/workspace/study/qemu
$ qemu-system-arm -M versatilepb -m 128M -dtb linux-5.10.2/arch/arm/boot/dts/versatile-pb.dtb -kernel linux-5.10.2/arch/arm/boot/zImage -initrd busybox-1.32.0/rootfs.img -nographic -append "root=/dev/ram rdinit=/sbin/init earlyprintk=serial,ttyS0 console=ttyAMA0"
```
## 5. Hello World

## 6. References
* https://gist.github.com/luk6xff/9f8d2520530a823944355e59343eadc1
* https://kipalog.com/posts/Build-va-chay-mot-ban-Linux-don-gian-tren-QEMU-ARM
* https://jasonblog.github.io/note/arm_emulation/compiling_linux_kernel_for_qemu_arm_emulator.html
* https://balau82.wordpress.com/2010/03/22/compiling-linux-kernel-for-qemu-arm-emulator/
* https://www.centennialsoftwaresolutions.com/post/build-the-linux-kernel-and-busybox-for-arm-and-run-them-on-qemu