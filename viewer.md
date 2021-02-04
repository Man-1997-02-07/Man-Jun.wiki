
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