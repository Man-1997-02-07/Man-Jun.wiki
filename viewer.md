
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





## 4.客户端检测视频解码能力（没有对应解码能力，spice-server无法切换视频编码方式）


- 下载源码（版本暂定）
	wget https://gstreamer.freedesktop.org/src/gst-libav/gst-libav-1.12.5.tar.xz （对应mjpeg）
	wget https://gstreamer.freedesktop.org/src/gst-plugins-good/gst-plugins-good-1.12.5.tar.xz （对应vpx）
	wget https://gstreamer.freedesktop.org/src/gst-plugins-ugly/gst-plugins-ugly-1.12.5.tar.xz （对应x264）
- 检查客户端解码能力
	gst-inspect-1.0 vpx
	客户端有vp8dec、vp9dec组件说明客户端支持vp8、vp9解码
	![图片描述](/tfl/pictures/202008/tapd_30215411_1596802950_61.png)
	gst-inspect-1.0 x264
	没有x264解码能力、只能编码，所以客户端切换h264，spice-server不会用h264编码
	![图片描述](/tfl/pictures/202008/tapd_30215411_1596803062_15.png)
	gst-inspect-1.0 avdec_mjpegb
	有avdec_mjpegb组件则客户端有mjpeg的解码能力
	![图片描述](/tfl/pictures/202008/tapd_30215411_1596803311_80.png)