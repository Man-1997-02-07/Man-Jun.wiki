# FreeRDP编译流程
### 注意：1.Ubuntu版本要对应源。2.不在共享文件夹下面编译。3. root用户模式编译，普通用户模式执行



# 一：linux环境配置

## Install Flatpak
To install Flatpak on Ubuntu 18.10 (Cosmic Cuttlefish) or later, simply run:
```
      sudo apt install flatpak
    
```
With older Ubuntu versions, the official Flatpak PPA is the recommended way to install Flatpak. To install it, run the following in a terminal:
```
      sudo add-apt-repository ppa:alexlarsson/flatpak
      sudo apt update
      sudo apt install flatpak
    
```
## Install the Software Flatpak plugin
The Flatpak plugin for the Software app makes it possible to install apps without needing the command line. To install, run:
```
      sudo apt install gnome-software-plugin-flatpak
    
```
Note: the Software app is distributed as a Snap since Ubuntu 20.04 and does not support graphical installation of Flatpak apps. Installing the Flatpak plugin will also install a deb version of Software and result in two Software apps being installed at the same time.

## Add the Flathub repository
Flathub is the best place to get Flatpak apps. To enable it, run:
```
      flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
    
```
 ##Restart
To complete setup, restart your system. Now all you have to do is [install some apps](https://flathub.org/)!





## other install

- Install `flatpak install flathub org.freedesktop.Platform//19.08` 
- Install `flatpak install flathub org.freedesktop.Platform.ffmpeg-full//19.08` 
- Install `flatpak install flathub org.freedesktop.Sdk//19.08` 





- Run `flatpak-builder --repo=repo <build dir> packaging/flatpak/com.freerdp.FreeRDP.json` from the checkout root
- For a easy to install package run `flatpak build-bundle repo com.freerdp.FreeRDP.flatpak com.freerdp.FreeRDP --runtime-repo=https://flathub.org/repo/flathub.flatpakrepo` 





- Run `flatpak-builder --repo=repo <build dir> packaging/flatpak/com.freerdp.FreeRDP.json` from the checkout root
- For a easy to install package run `flatpak build-bundle repo com.freerdp.FreeRDP.flatpak com.freerdp.FreeRDP --runtime-repo=https://flathub.org/repo/flathub.flatpakrepo` 


#### Installation

- Run

`flatpak-builder --repo=repo <build dir> packaging/flatpak/com.freerdp.FreeRDP.json` 

 from the checkout root
- For a easy to install package run

  `flatpak build-bundle repo com.freerdp.FreeRDP.flatpak com.freerdp.FreeRDP --runtime-repo=https://flathub.org/repo/flathub.flatpakrepo` 

 `flatpak install com.freerdp.FreeRDP.flatpak` 


- ##Traditional packages (`deb` and `rpm`)

#### Nightly build for debian based systems

 `sudo apt build-dep freerdp-x11`  or  `sudo apt build-dep freerdp2-x11` 
 `ln -s packaging/deb/freerdp-nightly debian` 
 `dpkg-buildpackage` 
#### Install the suggested base dependencies:

debian based

 `sudo apt-get install ninja-build build-essential git-core debhelper cdbs dpkg-dev autotools-dev cmake pkg-config xmlto libssl-dev docbook-xsl xsltproc libxkbfile-dev libx11-dev libwayland-dev libxrandr-dev libxi-dev libxrender-dev libxext-dev libxinerama-dev libxfixes-dev libxcursor-dev libxv-dev libxdamage-dev libxtst-dev libcups2-dev libpcsclite-dev libasound2-dev libpulse-dev libjpeg-dev libgsm1-dev libusb-1.0-0-dev libudev-dev libdbus-glib-1-dev uuid-dev libxml2-dev libgstreamer1.0-dev libgstreamer0.10-dev libgstreamer-plugins-base1.0-dev libgstreamer-plugins-base0.10-dev libfaad-dev libfaac-dev` 


Building 1.0.1 or master requires:
 `sudo apt-get install libavutil-dev libavcodec-dev libavresample-dev` 
rhel based

```
sudo yum install gcc cmake ninja-build openssl-devel libX11-devel libXext-devel libXinerama-devel libXcursor-devel \
  libXi-devel libXdamage-devel libXv-devel libxkbfile-devel alsa-lib-devel cups-devel ffmpeg-devel glib2-devel libusb-devel
```
Fedora 28 and close relatives

```
sudo dnf -y install ninja-build cups-devel dbus-glib-devel dbus-devel systemd-devel libuuid-devel pulseaudio-libs-devel gcc-c++ libXrandr-devel \
  faac faac-devel faad2-devel gsm-devel gcc cmake openssl-devel libX11-devel libXext-devel libXinerama-devel libXcursor-devel \
  libXi-devel libXdamage-devel libXv-devel libxkbfile-devel alsa-lib-devel cups-devel ffmpeg-devel glib2-devel libusb-devel
```
Optionally, you can install the following dependencies:
debian based
 `sudo apt-get install libcunit1-dev libdirectfb-dev xmlto doxygen libxtst-dev` 
where cunit is for the unit tests, directfb is for dfreerdp, xmlto is for man pages, and doxygen for API documentation.
#### Generating makefiles using cmake:

FreeRDP uses cmake to create the Makefiles necessary to build the project. The following cmake command turns on some common options (including USB redirect, various audio codecs, and sound subsystems)
 `cmake -GNinja -DCHANNEL_URBDRC=ON -DWITH_DSP_FFMPEG=ON -DWITH_CUPS=ON -DWITH_PULSE=ON -DWITH_FAAC=ON -DWITH_FAAD2=ON -DWITH_GSM=ON .` 
Review the output of your cmake command  __carefully__ : if you’re hoping to use a feature of FreeRDP, cmake must have that feature turned on (typically with a -DWITH_XXX=ON), and it also must find all the necessary files for that feature to be built. This will often include extra -dev or -devel packages which provide specific header files for the compilers used.
At this point, you can use  `ccmake .`  to reviews the build options selected and change them to your liking.
### Build:

 `cmake --build .`  will compile the project for you
If you are using Eclipse, you can also generate Eclipse project files:
 `cmake -G "Eclipse CDT4 - Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug -DWITH_SSE2=ON .` 
See [Build Options](https://github.com/FreeRDP/FreeRDP/wiki/Build-Options) for a list of options.
### Install:

 `cmake --build . --target install`  will install FreeRDP on your system
with  `cmake --build . --target package`  you can create tarballs for deployment.
You should now have xfreerdp installed in /usr/local/bin:

```
awake@envy:~$ which xfreerdp
/usr/local/bin/xfreerdp
```
And you should be able to review the build flags actually determined during the compilation:

```
awake@envy:~$ xfreerdp /buildconfig
This is FreeRDP version 2.0.0-dev3 (4d0876fcc)
Build configuration: BUILD_TESTING=OFF BUILTIN_CHANNELS=ON HAVE_AIO_H=1 HAVE_EXECINFO_H=1 HAVE_FCNTL_H=1 HAVE_INTTYPES_H=1 HAVE_JOURNALD_H=TRUE HAVE_MATH_C99_LONG_DOUBLE=1 HAVE_POLL_H=1 HAVE_PTHREAD_MUTEX_TIMEDLOCK=ON HAVE_PTHREAD_MUTEX_TIMEDLOCK_LIB=1 HAVE_PTHREAD_MUTEX_TIMEDLOCK_SYMBOL= HAVE_SYSLOG_H=1 HAVE_SYS_EVENTFD_H=1 HAVE_SYS_FILIO_H= HAVE_SYS_MODEM_H= HAVE_SYS_SELECT_H=1 HAVE_SYS_SOCKIO_H= HAVE_SYS_STRTIO_H= HAVE_SYS_TIMERFD_H=1 HAVE_TM_GMTOFF=1 HAVE_UNISTD_H=1 HAVE_XI_TOUCH_CLASS=1 WITH_ALSA=ON WITH_CCACHE=ON WITH_CHANNELS=ON WITH_CLIENT=ON WITH_CLIENT_AVAILABLE=1 WITH_CLIENT_CHANNELS=ON WITH_CLIENT_CHANNELS_AVAILABLE=1 WITH_CLIENT_COMMON=ON WITH_CLIENT_INTERFACE=OFF WITH_CUPS=OFF WITH_DEBUG_ALL=OFF WITH_DEBUG_CAPABILITIES=OFF WITH_DEBUG_CERTIFICATE=OFF WITH_DEBUG_CHANNELS=OFF WITH_DEBUG_CLIPRDR=OFF WITH_DEBUG_DVC=OFF WITH_DEBUG_KBD=OFF WITH_DEBUG_LICENSE=OFF WITH_DEBUG_MUTEX=OFF WITH_DEBUG_NEGO=OFF WITH_DEBUG_NLA=OFF WITH_DEBUG_NTLM=OFF WITH_DEBUG_RAIL=OFF WITH_DEBUG_RDP=OFF WITH_DEBUG_RDPDR=OFF WITH_DEBUG_RDPEI=OFF WITH_DEBUG_REDIR=OFF WITH_DEBUG_RFX=OFF WITH_DEBUG_RINGBUFFER=OFF WITH_DEBUG_SCARD=OFF WITH_DEBUG_SND=OFF WITH_DEBUG_SVC=OFF WITH_DEBUG_SYMBOLS=OFF WITH_DEBUG_THREADS=OFF WITH_DEBUG_TIMEZONE=OFF WITH_DEBUG_TRANSPORT=OFF WITH_DEBUG_TSG=OFF WITH_DEBUG_TSMF=OFF WITH_DEBUG_WND=OFF WITH_DEBUG_X11=OFF WITH_DEBUG_X11_CLIPRDR=OFF WITH_DEBUG_X11_LOCAL_MOVESIZE=OFF WITH_DEBUG_XV=OFF WITH_DIRECTFB=OFF WITH_DSP_EXPERIMENTAL=OFF WITH_DSP_FFMPEG=ON WITH_EVENTFD_READ_WRITE=1 WITH_FAAC=ON WITH_FAAD2=OFF WITH_FFMPEG=TRUE WITH_FFMPEG=TRUE WITH_GFX_H264=ON WITH_GPROF=OFF WITH_GSM=OFF WITH_GSSAPI=OFF WITH_GSTREAMER_0_10=OFF WITH_GSTREAMER_1_0=OFF WITH_ICU=OFF WITH_IPP=OFF WITH_JPEG=OFF WITH_LAME=OFF WITH_LIBRARY_VERSIONING=ON WITH_LIBSYSTEMD=ON WITH_MACAUDIO=OFF WITH_MACAUDIO=OFF WITH_MACAUDIO_AVAILABLE=0 WITH_MANPAGES=ON WITH_MBEDTLS=OFF WITH_OPENH264=OFF WITH_OPENSLES=OFF WITH_OPENSSL=ON WITH_OSS=ON WITH_PCSC=OFF WITH_PROFILER=OFF WITH_PULSE=ON WITH_SAMPLE=OFF WITH_SANITIZE_ADDRESS=OFF WITH_SANITIZE_ADDRESS_AVAILABLE=1 WITH_SANITIZE_MEMORY=OFF WITH_SANITIZE_MEMORY_AVAILABLE=1 WITH_SANITIZE_THREAD=OFF WITH_SANITIZE_THREAD_AVAILABLE=1 WITH_SERVER=OFF WITH_SERVER_INTERFACE=ON WITH_SMARTCARD_INSPECT=OFF WITH_SSE2=ON WITH_THIRD_PARTY=OFF WITH_URBDRC_CLIENT=ON WITH_VALGRIND_MEMCHECK=OFF WITH_VALGRIND_MEMCHECK_AVAILABLE=1 WITH_WAYLAND=OFF WITH_X11=ON WITH_X264=OFF WITH_XCURSOR=ON WITH_XEXT=ON WITH_XFIXES=ON WITH_XI=ON WITH_XINERAMA=ON WITH_XKBFILE=ON WITH_XRANDR=OFF WITH_XRENDER=ON WITH_XSHM=ON WITH_XV=ON WITH_ZLIB=ON
Build type:          Debug
CFLAGS:               -fPIC -Wall -Wno-unused-result -Wno-unused-but-set-variable -Wno-deprecated-declarations -fvisibility=hidden -Wimplicit-function-declaration -Wredundant-decls -g
Compiler:            GNU, 8.1.1
Target architecture: x64
```
Plugins are installed in /usr/local/lib(64)/freerdp:

```
awake@envy:/usr/local/lib64/freerdp$ ls
ibaudin-client-alsa.so  libdisp-client.so   libgeometry-client.so  librdpgfx-client.so       librdpsnd-client-oss.so       libtsmf-client-ffmpeg-decoder.so  libvideo-client.so
libaudin-client-oss.so   libdrive-client.so  libparallel-client.so  librdpsnd-client-alsa.so  libserial-client.so           libtsmf-client-oss-audio.so
libaudin-client.so       libecho-client.so   librdpei-client.so     librdpsnd-client-fake.so  libtsmf-client-alsa-audio.so  libtsmf-client.so
```
After launching FreeRDP at least once, ~/.freerdp will be created to store known hosts:

```
awake@envy:~/.freerdp$ ls
cacert  known_hosts
```
CA certificates can be added to ~/.freerdp/cacert for additional trusted CAs.
#### Uninstall:

To uninstall by deleting all created files run:
 `sudo xargs rm < install_manifest.txt` 


# 二：Window/vs2019环境配置
### 注意：
1.![图片描述](/tfl/captures/2020-10/tapd_30215411_base64_1602322215_38.png)（vs2019命令行）

### Prerequisites


- Visual Studio or Windows SDK
- [meson](https://mesonbuild.com/) (also contains ‘ninja’)
- [cmake](https://cmake.org/)
- [nasm](https://www.nasm.us/)
- [perl](https://www.perl.org/)
- [openh264](https://www.openh264.org/) (optional, but highly recommended for GFX-AVC modes)
- [openssl](https://www.openssl.org/)
- [freerdp](https://github.com/FreeRDP/FreeRDP)


### Obtaining the source

This will check out current master of dependencies. If specific

```
git clone https://github.com/cisco/openh264.git -b<branch|tag>

git clone https://github.com/openssl/openssl.git -b<branch|tag>

git clone https://github.com/FreeRDP/freerdp.git -b<branch|tag>
```


### Building

#### OpenH264


```
meson setup <path to source> <path to build directory>
meson configure <path to build directory> -Dprefix=<path to install directory> -Dbuildtype=release
ninja install
```
#### OpenSSL


```
cd  <path to build directory>
perl <path to source>/Configure shared --prefix=<path to install directory> VC-WIN32 (or `VC-WIN64A` for 64 bit builds)
nmake depend
nmake install_dev
```



#### 下载 `libusb`


下载地址 https://libusb.info/ 
 `Downloads`   `->`   `Latest Windows Binaries` ![在这里插入图片描述](https://www.pianshen.com/images/657/d475164075651df97259c14fe773aef1.png)

## 生成VS20xx解决方案
#### 1、配置FreeRDP源码和生成路径
![图片描述](/tfl/captures/2020-10/tapd_30215411_base64_1602323116_14.png)
F:\IoT\FreeRDP是源码目录，F:\IoT\FreeRDP.build是生成的工程目录。
#### 2、选择要生成的解决方案
点击Configure弹出如下图的界面，选择要生成的解决方案，点击Finish开始配置。
![图片描述](/tfl/captures/2020-10/tapd_30215411_base64_1602323136_74.png)
等待一段时间会报错，查看错误信息，发现libusb路径没有配置。
![图片描述](/tfl/captures/2020-10/tapd_30215411_base64_1602323204_71.png)
配置libusb路径
![图片描述](/tfl/captures/2020-10/tapd_30215411_base64_1602323240_4.png)
#### 3、配置libusb路径
![图片描述](/tfl/captures/2020-10/tapd_30215411_base64_1602323314_47.png)
点击Configure等待Configuring done
![图片描述](/tfl/captures/2020-10/tapd_30215411_base64_1602323332_94.png)
#### 4、生成解决方案
点击Generate生成解决方案，等待输出Generating done
![图片描述](/tfl/captures/2020-10/tapd_30215411_base64_1602323478_90.png)
## 编译FreeRDP解决方案
#### 1、修改项目属性
点击Open Project打开解决方案
修改freerdp-client项目属性
在属性->链接器->输入->附加的依赖项中增加
…\Debug\libusb-1.0.lib
![图片描述](/tfl/captures/2020-10/tapd_30215411_base64_1602323500_54.png)
将F:\IoT\libusb\MS64\dll下的全部文件复制到F:\IoT\FreeRDP.build\Debug
注：编译Release版本，按上面的方法修改Release属性即可。
#### 2、编译解决方案
按F7生成解决方案
Debug目录下生成的wfreerdp.exe就是RDP客户端。
![图片描述](/tfl/captures/2020-10/tapd_30215411_base64_1602323533_76.png)
#### 3、测试
创建快捷方式：
![图片描述](/tfl/captures/2020-10/tapd_30215411_base64_1602323588_91.png)
修改目标：
F:\IoT\FreeRDP.build\Debug\wfreerdp.exe /u:admin /p:123456 /w:1366 /h:768 /v:192.168.1.111:3389 /f
命令行参数说明:
/u:admin用户名/p:123456密码/w:1366宽/h:768高/v:192.168.1.111:3389远程主机IP和端口/f全屏窗口。
4、使用wfreerdp.exe时需要打包的dll(Release版)
![图片描述](/tfl/captures/2020-10/tapd_30215411_base64_1602323627_70.png)

# 三：linux环境下Afreerdp-APK编译流程

##1.安装eclipse搭建android编译环境并编译APK
###1.1 项目代码
https://github.com/FreeRDP/FreeRDP.git		分支stable-1.1(6年前)----包含所有CMAKE-AndroidToolchain.cmake
###1.2 具体编译流程
https://blog.csdn.net/qq_21586317/article/details/90302083   编译：/usr/local/freeRDP/FreeRDP/client/Android/FreeRDPCore/libs/armeabi-v7a/   -------->libfreerdp-android.so

###1.3 eclipse搭建android编译环境，加载安卓项目编译APK
####1.3.1.Cmake/make-编译相关问题
 <1> Cmake
 cmake -配置完成-完成生成-构建文件已写入：/ usr / local / freeRDP / FreeRDP
 cmake -DCMAKE_TOOLCHAIN_FILE=cmake/AndroidToolchain.cmake -DCMAKE_BUILD_TYPE=Debug -DPKG_CONFIG_EXECUTABLE="/usr/local/pkgconfig/bin" -DANDROID_NDK="/usr/local/ndk/android-ndk-r9d" -DFREERDP_ANDROID_EXTERNAL_SSL_PATH="/usr/local/openssl-ndk/android-external-openssl-ndk-static" -DANDROID_BUILD_JAVA=OFF -DCMAKE_MAKE_PROGRAM="%ANDROID_NDK%/prebuilt/linux-x86_64/bin/make.exe"
 <2> make
  include <sys/select.h> 解决unknown type name 'fd_set'
  include <fcntl.h> 解决'O_TRUNC' undeclared (first use in this function)
  
 ####1.3.2.ubuntu下Android开发环境的搭建：eclipse+SDK详细安装教程+常见问题及其解决方案
 https://blog.csdn.net/u012673089/article/details/48935573
 
 ####1.3.3.Android SDK Manager详解
 https://blog.csdn.net/yangaiyu/article/details/106904611
 
 ####1.3.4.eclipse新建安卓项目
 https://jingyan.baidu.com/article/c33e3f48dfc009ea15cbb5b3.html
 <1> eclipse新建安卓项目点击finish后窗口无法关闭
 https://www.bbsmax.com/A/mo5keRlQzw/
 <2> eclipse已有选在的项目会出现信息错误，导致无法导入
 https://jingyan.baidu.com/article/2f9b480d928a8341cb6cc285.html
 
 ####1.3.5.NDK编译的文件如何加载到Android项目
 https://blog.csdn.net/chen_jie_2010/article/details/7279556


##2.安装Android Studio编译APK
###2.1 项目代码
https://github.com/FreeRDP/FreeRDP.git		分支stable-2.0(最新/同master)----引用上述分支Cmake
###2.2 具体编译流程
https://github.com/FreeRDP/FreeRDP/blob/master/docs/README.android
###2.3 其他问题
####1. 在线安装Android Studio（Cmake等工具）
####2.执行相关脚本生成不同环境下的so
./scripts/android-build-freerdp.sh --ndk <ANDROID_NDK> --sdk <ANDROID_SDK>   执行出错（猜想：当前是linux x86_64环境不支持arm-linux交叉编译，ndk试过高版本也会出错！！！）
ifdef WITH_SSE2
include <emmintrin.h>
elif defined(WITH_NEON)
include <arm_neon.h>
endif
####3.对比了官网的APK,的确没有完成上述编译过程，无法生成* armeabi-v7a  * x86 * arm64-v8a * x86_64这些平台所需要的SO文件，通过Android Studio导入项目后，生成的APK能正常安装，但是一连接就会闪退！！！