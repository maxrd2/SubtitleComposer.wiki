Since a lot of distros do not include recent Subtitle Composer version in their packages you should build it from sources to get the latest features. To install it under your $HOME/subtitlecomposer (no need for root privileges, and you can uninstall by simply deleting that directory) you can do something like this:

1. Install all build dependencies and their dev packages:
```bash
### Arch Linux:
sudo pacman -S git curl kcoreaddons sonnet kcodecs kross kxmlgui ki18n ffmpeg cmake extra-cmake-modules
# Install recommended GStreamer and MPV
sudo pacman -S gstreamer libmpv
# Install optional packages
sudo pacman -S phonon4qt5 xine-lib kross-interpreters ruby python

### Ubuntu 16.04, Mint 18.2 (can someone please confirm if this is same on debian and other versions?):
# if your distro doesn't have ffmpeg v3+ you can install it from ppa:jonathonf/ffmpeg-3
sudo apt-get install build-essential git cmake extra-cmake-modules qtdeclarative5-dev kross-dev libavformat-dev
# Install recommended GStreamer and MPV
sudo apt-get install libgstreamer1.0-dev libgstreamer-plugins-good1.0-dev libgstreamer-plugins-base1.0-dev libmpv-dev
# Install optional packages
sudo apt-get install libphonon4qt5-dev libphonon4qt5experimental-dev libxine2-dev
```
2. Eventually build and install optional dependecies:
xine-lib (lib)mpv gstreamer
3. Prepare build/install location
```bash
scpath="$HOME/subtitlecomposer"
mkdir -p $scpath/src
export PKG_CONFIG_PATH=$scpath/lib/pkgconfig:$PKG_CONFIG_PATH
```
4. If you want to use Qt/KDE/Frameworks that are not installed in standard prefix/location do this:
```bash
export CMAKE_PREFIX_PATH=/path/to/your/kde:/path/to/your/qt:/path/to/something-else:$CMAKE_PREFIX_PATH
```
5. Build/install sphinxbase
```bash
curl -L "http://downloads.sourceforge.net/project/cmusphinx/sphinxbase/5prealpha/sphinxbase-5prealpha.tar.gz" | tar -xz -C $scpath/src
cd $scpath/src/sphinxbase-5prealpha
./configure --prefix=$scpath --without-python
make -j4
make install
```
6. Build/install pocketsphinx
```bash
curl -L "http://downloads.sourceforge.net/cmusphinx/pocketsphinx/5prealpha/pocketsphinx-5prealpha.tar.gz" | tar -xz -C $scpath/src
cd $scpath/src/pocketsphinx-5prealpha
./configure --prefix=$scpath --without-python
make -j4
make install
```
7. Clone subtitlecomposer git repository
```bash
git clone https://github.com/maxrd2/subtitlecomposer.git $scpath/src/subtitlecomposer
```
8. Build/install subtitlecomposer
```bash
cd $scpath/src/subtitlecomposer
export CMAKE_PREFIX_PATH=$scpath:$CMAKE_PREFIX_PATH
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$scpath -DKDE_INSTALL_LIBDIR=lib -DKDE_INSTALL_USE_QT_SYS_PATHS=ON -DBUILD_TESTING=OFF -DCMAKE_CXX_FLAGS="-I $scpath/include"
make -j4
make install
```
9. You can start Subtitle Composer by invoking following
```bash
XDG_DATA_HOME=$scpath/share $scpath/bin/subtitlecomposer
```
10. To add it to KDE start menu, finder and file associations
```bash
mkdir -p $HOME/.local/share/applications
sed -r -e 's/^Exec=/\0XDG_DATA_HOME='${scpath//\//\\\/}'\/share\/ '${scpath//\//\\\/}'\/bin\//' -e 's/^(Icon=).*$/\1'${scpath//\//\\\/}'\/share\/icons\/hicolor\/128x128\/apps\/subtitlecomposer.png/' $scpath/share/applications/subtitlecomposer.desktop > $HOME/.local/share/applications/subtitlecomposer.desktop
```
