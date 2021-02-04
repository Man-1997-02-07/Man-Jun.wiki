
# 编译环境:Ubuntu19.10

# 编译步骤：

## 1. spice-protocal编译：

- ./configure
- make
- make install

## 2. spice-gtk编译：

- 相关依赖包安装：
apt install  libjson-glib-dev libgstreamer1.0-dev   libpixman-1-dev  libcairo2-dev  libjpeg8-dev libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev liblz4-dev libcacard-dev libsasl2-dev libusbredirparser-dev libusbredirhost-dev  libusb-1.0-0-dev
apt install python3-pip
pip3 install meson==0.49 
pip3 install six pyparsing ninja

- 开始编译：
meson setup build
cd build
meson install

## 3. remote-viewer编译：

- 相关依赖包安装：
apt-get install intltool libgtk-3-dev libxml2-dev libspice-client-gtk-3.0-dev libvirt-dev libvirt-glib-1.0-dev libgovirt-dev

- 开始编译
mkdir build-linux
../configure  --without-gtk-vnc --with-spice-gtk --without-ovirt --with-libvirt
make && make install



编译环境:arm
## pango库的问题
- 版本要1.42的，1.40的版本没有pango_font_description_set_variations函数！但gtk+-3.0是需要这个函数的。


## 字体乱码问题
- Fontconfig error: Cannot load default config file的问题：要配置2个环境变量
	export FONTCONFIG_PATH=/etc/fonts
	export FONTCONFIG_FILE=fonts.conf


## libsoup-2.52.2版本的编译问题
- 如果configure 遇到vala和tls模块报错可以./configure --enable-vala=no --disable-tls-check，这两个模块可以没有。


## spice-gtk编译问题
- ...are only allowed in C99 mode
	在源码根目录下以此执行：meson setup build 、cd build 、meson configure -D c_std=gnu99 、meson install 即可

- 在spice-marshal.txt文件下报错（可能无法自动生成一些.h)
	glib-genmarshal --version看一下版本，确认至少为2.56.4，如果版本过低需要升级glib-2.0（至少为2.56.4）


## virt-viewer编译问题
- checking for xgettext时候报错：会说configure的IT_PROG_INTLTOOL(0.35.0)无法识别
xgettext  --verion 确定版本：0.19.8.1（至少是这个版本）、对应gettext-0.19.8.1软件包
aclocal --version 确定版本：1.16.1（至少是这个版本）、对应automake-1.16.1软件包
intltoolize --version 确定版本：0.35.0（至少是这个）、对用intltool-0.35软件包
	


## 部分库版本建议
- glib-2.0: 最低2.56.4，最好是2.58及以上（2.58及以上的版本可以编译更新版本的libsoup）
- gtk+-3.0: 3.22及以上，否则spice-gtk检测会跳过gtk+-3.0则无法编译出libspice-client-gtk-3.0这个库以及spicy（且不会报错）
- libsoup: 2.52.2及以上： 否则soup_server_listen_all等接口以及SOUP_SERVER_LISTEN_IPV4_ONLY等宏会不识别

编译环境:windows
## 1、Msys2的编译环境搭建
### 1.1 windows安装msys2

去清华大学下载并根据教程：https://mirrors.tuna.tsinghua.edu.cn/help/msys2/ 
### 1.2 msys2配置国内源

编辑 `/etc/pacman.d/mirrorlist.mingw32` ，修改为：

```
##
## 32-bit Mingw-w64 repository mirrorlist
##

## Primary
## msys2.org
Server = http://mirrors.ustc.edu.cn/msys2/mingw/i686/
Server = http://repo.msys2.org/mingw/i686
Server = http://downloads.sourceforge.net/project/msys2/REPOS/MINGW/i686
Server = http://www2.futureware.at/~nickoe/msys2-mirror/i686/
```


编辑 `/etc/pacman.d/mirrorlist.mingw64` ，修改为：
```
##
## 64-bit Mingw-w64 repository mirrorlist
##

## Primary
## msys2.org
Server = http://mirrors.ustc.edu.cn/msys2/mingw/x86_64/
Server = http://repo.msys2.org/mingw/x86_64
Server = http://downloads.sourceforge.net/project/msys2/REPOS/MINGW/x86_64
Server = http://www2.futureware.at/~nickoe/msys2-mirror/x86_64/
Server = http://mirror.bit.edu.cn/msys2/REPOS/
```


编辑 `/etc/pacman.d/mirrorlist.msys` ，在文件开头添加：


```
##
## MSYS2 repository mirrorlist
##

## Primary
## msys2.org
Server = http://mirrors.ustc.edu.cn/msys2/msys/$arch/
Server = http://repo.msys2.org/msys/$arch
Server = http://downloads.sourceforge.net/project/msys2/REPOS/MSYS2/$arch
Server = http://www2.futureware.at/~nickoe/msys2-mirror/msys/$arch/
```

然后执行 pacman -Sy 刷新软件包数据即可。

## 2、安装依赖包

编译64bit，通过MSYS2 MinGW 64-bit启动msys2的shell; 编译32bit，通过MSYS2 MinGW 32-bit启动msys2的shell;


#### 安装

 `pacman -S make git  autoconf  automake-wrapper` 

##### 安装64bit的依赖包:
```
pacman -S mingw-w64-x86_64-gcc mingw-w64-x86_64-make mingw-w64-x86_64-cmake mingw-w64-x86_64-cairo mingw-w64-x86_64-pixman mingw-w64-x86_64-openssl mingw-w64-x86_64-glib2 mingw-w64-x86_64-nspr mingw-w64-x86_64-nss mingw-w64-x86_64-libjpeg-turbo mingw-w64-x86_64-json-glib mingw-w64-x86_64-gstreamer mingw-w64-x86_64-gst-plugins-bad mingw-w64-x86_64-gst-plugins-base mingw-w64-x86_64-gst-plugins-good mingw-w64-x86_64-gst-plugins-ugly mingw-w64-x86_64-gtk3 libltdl mingw-w64-x86_64-libusb mingw-w64-x86_64-usbredir mingw-w64-x86_64-nss mingw-w64-x86_64-cyrus-sasl mingw-w64-x86_64-lz4 mingw-w64-x86_64-phodav mingw-w64-x86_64-dbus-glib mingw-w64-x86_64-gobject-introspection mingw-w64-x86_64-phodav mingw-w64-x86_64-vala mingw-w64-x86_64-meson mingw-w64-x86_64-ninja intltool mingw-w64-x86_64-icoutils dos2unix mingw-w64-x86_64-libgsf bison libutil-linux-devel mingw-w64-x86_64-gtk-doc 
```


##### 安装32bit的依赖包:

```
pacman -S mingw-w64-i686-gcc mingw-w64-i686-make mingw-w64-i686-cmake mingw-w64-i686-cairo mingw-w64-i686-pixman mingw-w64-i686-openssl mingw-w64-i686-glib2 mingw-w64-i686-nspr mingw-w64-i686-nss mingw-w64-i686-libjpeg-turbo mingw-w64-i686-json-glib mingw-w64-i686-gstreamer mingw-w64-i686-gst-plugins-bad mingw-w64-i686-gst-plugins-base mingw-w64-i686-gst-plugins-good mingw-w64-i686-gst-plugins-ugly mingw-w64-i686-gtk3 libltdl mingw-w64-i686-libusb mingw-w64-i686-usbredir mingw-w64-i686-nss mingw-w64-i686-cyrus-sasl mingw-w64-i686-lz4 mingw-w64-i686-phodav mingw-w64-i686-dbus-glib mingw-w64-i686-gobject-introspection mingw-w64-i686-phodav mingw-w64-i686-vala mingw-w64-i686-meson mingw-w64-i686-ninja intltool mingw-w64-i686-icoutils dos2unix mingw-w64-i686-libgsf bison libutil-linux-devel mingw-w64-i686-gtk-doc
```

## 3、编译
##### 下载adp
`git  clone  http://192.168.201.240/cloud/adp.git`


##### 编译spice-protocol


```
cd spice-protocol 

./configure
make 
make install
```


##### 编译spice-gtk


```
cd spice-gtk-0.38

meson build(重新配置执行 meson setup --wipe  build)
meson compile -C build
meson install -C  build
```


##### 编译virt-viewer


```
cd virt-viewer

chmod +x configure
mkdir build-linux
cd build-linux/
../configure  --without-gtk-vnc --with-spice-gtk --without-ovirt --without-libvirt
make -j4
make install
```

## 4.打包
### 4.1准备工具
好压(2345好压)
### 4.2替换最新的文件
安装msi之后把C:\Program Files\TopViewer1.0拷贝出来备用。在TopViewer1.0目录下执行:（用mingw64 shell 执行）
```
find -type f  | awk '{print "cp /c/msys64/mingw64" substr($1,2)  "   /f/TopViewer1.0" substr($1,2)}' > cp.sh

./cp.sh
```
把所有依赖替换成msys2中刚下载的依赖。


### 4.3 打包成exe

需要打包的Top-Viewer中应有下图内容:
![图片描述](/tfl/pictures/202009/tapd_30215411_1601199371_66.png)


在TopViewer1.0下打包除了cp.sh的所有内容，具体参考
`https://blog.csdn.net/DearMorning/article/details/90143823 `
在自解压选项->解压->解压路径中写入：
`C:\Program Files\TopViewer1.0`

在自解压选项->解压->解压后运行中写入：
`C:\Program Files\TopViewer1.0\vdiagent.exe`

在自解压选项->模式->安静模式->选择隐藏启动对话框

在自解压选项->注册表写入(不用点击添加键值，直接把一下内容复制进去即可)：
```
[HKEY_CLASSES_ROOT\spice]
"URL Protocol"=""

[HKEY_CLASSES_ROOT\spice\DefaultIcon]
""=""

[HKEY_CLASSES_ROOT\spice\shell]
""=""

[HKEY_CLASSES_ROOT\spice\shell\open]
""=""

[HKEY_CLASSES_ROOT\spice\shell\open\command]
""="\"C:\\Program Files\\TopViewer1.0\\bin\\top-viewer.exe\" \"%1\""

[HKEY_LOCAL_MACHINE\Software\spice-space.org\spicex]
"client"="C:\\Program Files\\TopViewer1.0\\bin\\top-viewer.exe  --spice-controller"

[HKEY_LOCAL_MACHINE\Software\Microsoft\Internet Explorer\Low Rights\ElevationPolicy\{96190E9D-6FBB-64DB-9095-29F6FDE0B897}]
"AppPath"="C:\\Program Files\\TopViewer1.0\\bin"

[HKEY_LOCAL_MACHINE\Software\Microsoft\Internet Explorer\Low Rights\ElevationPolicy\{96190E9D-6FBB-64DB-9095-29F6FDE0B897}]
"AppName"="top-viewer.exe"

[HKEY_LOCAL_MACHINE\Software\Microsoft\Internet Explorer\Low Rights\ElevationPolicy\{96190E9D-6FBB-64DB-9095-29F6FDE0B897}]
"Policy"=dword:00000003

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Run]
"TOP-VDIAGENT"="C:\\Program Files\\TopViewer1.0\\vdiagent.exe"
```
点击确定，压缩包制作完成。



Fedora33下编译virt-viewer流程

1.编译gstream套件
-----------------交叉编译gstreamer-1.18.0的问题----------------
1>.meson --cross-file cross_file.txt builddir
遇到：Program flex win_flex found: NO   ---->  yum install flex.x86_64
遇到：Program bison win_bison found: NO  ----->  yum install bison.x86_64

2>.meson configure builddir/  -Dprefix=/usr/x86_64-w64-mingw32/sys-root/mingw

3>.meson compile -C  builddir/

4>.meson install -C  builddir/

---------------------交叉编译gst-plugins-base-1.18.0---------------
meson交叉编译4步同上
在compile时遇到的问题：../tests/examples/gl/sdl/sdlshare2.c:106:54: error: 'GL_CLAMP_TO_EDGE' undeclared (first use in this function)
解决：直接在gst-plugins-base-1.18.0/tests/examples/gl/sdl/sdlshare2.c里面把GL_CLAMP_TO_EDGE换成0x812F即可


-------------------交叉编译gst-plugins-good-1.18.0-----------
meson交叉编4步即可



-------------------交叉编译gst-plugins-bad-1.18.0-----------
在第一步--cross-file时报错:meson.build:1:0: ERROR: Unknown compiler
解决：修改meson.build的第一行，project('gst-plugins-bad', 'c', 'c++',  修改为project('gst-plugins-bad', 'c',
再在gst_version_is_dev后面加入have_cxx = add_languages('cpp', native: false, required: false)

2.编译spice-gtk
1>.meson --cross-file cross_file.txt builddir
2>.meson configure builddir/  -Dprefix=/usr/x86_64-w64-mingw32/sys-root/mingw
3>.meson compile -C  builddir/
4>.meson install -C  builddir/


------------------cross_file.txt文件内容---------
[host_machine]
system = 'windows'
cpu_family = 'x86_64'(编32位x86_64换为x86)
cpu = 'x86_64'
endian = 'little'

[properties]
c_args = []
c_link_args = []

[binaries]
c = 'x86_64-w64-mingw32-gcc'(编32位x86_64换为i686)
cpp = 'x86_64-w64-mingw32-g++'
ar = 'x86_64-w64-mingw32-ar'
ld = 'x86_64-w64-mingw32-ld'
objcopy = 'x86_64-w64-mingw32-objcopy'
strip = 'x86_64-w64-mingw32-strip'
pkgconfig = 'x86_64-w64-mingw32-pkg-config'
windres = 'x86_64-w64-mingw32-windres'
------------------------------------------------------------------

3.编译virt-viewer
参照adp/virt-viewer下的README.md
### Build Spice Connector

#### 1.Prepare
```
OS: Fedora 29

Packages:
    yum groupinstall "Development Tools"
    yum install mingw* wine intltool glib2-devel icoutils msitools
```

#### 2.Compile
```
cd virt-viewer

32bit:
  mingw32-configure --with-gtk=3.0 --with-spice-gtk
  mingw32-make
  mingw32-make install

64bit:
  mingw64-configure --with-gtk=3.0 --with-spice-gtk
  mingw64-make
  mingw64-make install
```

#### 3.Build MSI
```
cd data

    make msi
```