A lot of distros do not include recent Subtitle Composer version in their packages.
You should build it from sources to:

  * try the latest improvements
  * produce useful bug reports with useful stack trace

All sources and binaries will end up in $HOME/subtitlecomposer (no need for root privileges, and you can uninstall by simply deleting that directory). You can tweak that directory in step 2 below.

### 1. Install all build dependencies and their dev packages:
#### Arch Linux:
```bash
sudo pacman -S git curl kcoreaddons sonnet kcodecs kross kxmlgui ki18n ffmpeg cmake extra-cmake-modules autoconf automake libtool
# Install recommended GStreamer and MPV
sudo pacman -S gstreamer libmpv
# Install optional packages
sudo pacman -S phonon4qt5 xine-lib kross-interpreters ruby python
```

#### Ubuntu Trusty
```bash
sudo apt-get install build-essential git cmake extra-cmake-modules kross-dev autoconf automake libtool
# Add FFmpeg 3 PPA and install
sudo add-apt-repository ppa:mc3man/trusty-media
sudo apt-get install libavformat-dev
# Add Qt 5.9 PPA and install
sudo add-apt-repository ppa:beineri/opt-qt596-trusty
sudo apt-get install qt59-meta-minimal
. /opt/qt59/bin/qt59-env.sh
# Install recommended GStreamer and MPV
sudo apt-get install libgstreamer1.0-dev libgstreamer-plugins-good1.0-dev libgstreamer-plugins-base1.0-dev libmpv-dev
# Install optional packages
sudo apt-get install libphonon4qt5-dev libphonon4qt5experimental-dev libxine2-dev
```

#### Ubuntu Xenial
```bash
sudo apt-get install build-essential git cmake extra-cmake-modules kross-dev autoconf automake libtool
# Add FFmpeg 3 PPA and install
sudo add-apt-repository ppa:mc3man/xerus-media
sudo apt-get install libavformat-dev
# Add Qt 5.9 PPA and install
sudo add-apt-repository ppa:beineri/opt-qt596-xenial
sudo apt-get install qt59-meta-minimal
. /opt/qt59/bin/qt59-env.sh
# Install recommended GStreamer and MPV
sudo apt-get install libgstreamer1.0-dev libgstreamer-plugins-good1.0-dev libgstreamer-plugins-base1.0-dev libmpv-dev
# Install optional packages
sudo apt-get install libphonon4qt5-dev libphonon4qt5experimental-dev libxine2-dev
```

#### Ubuntu Bionic
```bash
sudo apt-get install build-essential git cmake extra-cmake-modules kross-dev qtdeclarative5-dev autoconf automake libtool
# Add FFmpeg 3 PPA and install
sudo add-apt-repository ppa:mc3man/bionic-media
sudo apt-get install libavformat-dev
# Install recommended GStreamer and MPV
sudo apt-get install libgstreamer1.0-dev libgstreamer-plugins-good1.0-dev libgstreamer-plugins-base1.0-dev libmpv-dev
# Install optional Xine and Phonon
sudo apt-get install libphonon4qt5-dev libphonon4qt5experimental-dev libxine2-dev
```

### 2. Prepare build/install location
All sources/binaries will end up in subtitlecomposer directory in your home dir. Change the first line below to install/download elsewhere.
```bash
scpath="$HOME/subtitlecomposer"
mkdir -p $scpath/src
export PKG_CONFIG_PATH=$scpath/lib/pkgconfig:$PKG_CONFIG_PATH
```
If you want to use Qt/KDE/Frameworks that are not installed in standard prefix/location do this:
```bash
export CMAKE_PREFIX_PATH=/path/to/your/kde:/path/to/your/qt:/path/to/something-else:$CMAKE_PREFIX_PATH
```

### 3. Build/install sphinxbase
```bash
curl -L 'https://github.com/cmusphinx/sphinxbase/archive/master.tar.gz' | tar -xz -C $scpath/src sphinxbase-master
cd $scpath/src/sphinxbase-master
autoreconf -ivf
./configure --prefix=$scpath --without-python
make -j4
make install
```

### 4. Build/install pocketsphinx
```bash
curl -L 'https://github.com/cmusphinx/pocketsphinx/archive/master.tar.gz' | tar -xz -C $scpath/src pocketsphinx-master
cd $scpath/src/pocketsphinx-master
autoreconf -ivf
./configure --prefix=$scpath --without-python
make -j4
make install
```

### 5. Clone subtitlecomposer git repository
```bash
git clone https://invent.kde.org/kde/subtitlecomposer.git $scpath/src/subtitlecomposer
```
You can `git checkout` some particular branch or apply patches/changes to source at this point.

### 6. Build/install subtitlecomposer
```bash
cd $scpath/src/subtitlecomposer
export CMAKE_PREFIX_PATH=$scpath:$CMAKE_PREFIX_PATH
cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_INSTALL_PREFIX=$scpath -DKDE_INSTALL_LIBDIR=lib -DKDE_INSTALL_USE_QT_SYS_PATHS=ON -DBUILD_TESTING=OFF -DCMAKE_CXX_FLAGS="-I $scpath/include"
make -j4
make install
```

### 7. You can start Subtitle Composer by invoking following
```bash
XDG_DATA_HOME=$scpath/share $scpath/bin/subtitlecomposer
```

### 8. To add it to (KDE) start menu, finder and file associations
```bash
mkdir -p $HOME/.local/share/applications
sed -r -e 's/^Exec=/\0XDG_DATA_HOME='${scpath//\//\\\/}'\/share\/ '${scpath//\//\\\/}'\/bin\//' -e 's/^(Icon=).*$/\1'${scpath//\//\\\/}'\/share\/icons\/hicolor\/128x128\/apps\/subtitlecomposer.png/' $scpath/share/applications/subtitlecomposer.desktop > $HOME/.local/share/applications/subtitlecomposer.desktop
xdg-desktop-menu forceupdate --mode user
```

### 9. Completely uninstall the built app, desktop entry and sources
```bash
scpath="$HOME/subtitlecomposer"
rm -rf $scpath $HOME/.local/share/applications/subtitlecomposer.desktop
```
