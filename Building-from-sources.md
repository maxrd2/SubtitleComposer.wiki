Since a lot of distros do not include recent Subtitle Composer version in their packages you can build it from sources. To install it under your $HOME/subtitlecomposer (no need for root privileges) you should so something like this:

1. Install all build dependencies and their dev packates:
kcoreaddons sonnet kcodecs kross kxmlgui ki18n gstreamer cmake extra-cmake-modules
2. Eventually build and install optional dependecies:
xine-lib (lib)mpv pocketsphinx
3. Prepare build/install location
```bash
cd ~
mkdir subtitlecomposer
```
4. Clone subtitlecomposer git repository
```bash
git clone https://github.com/maxrd2/subtitlecomposer.git subtitlecomposer-src
```
5. Start the build process
```bash
cd subtitlecomposer-src
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$HOME/subtitlecomposer -DLIB_INSTALL_DIR=lib -DKDE_INSTALL_USE_QT_SYS_PATHS=ON -DBUILD_TESTING=OFF
make -j4
```
6. And when it's done install it to directory created in step 3
```bash
make install
```
7. You can start Subtitle Composer by invoking following
```bash
XDG_DATA_HOME=$HOME/subtitlecomposer/share ~/subtitlecomposer/bin/subtitlecomposer
```
8. To add it to KDE start menu, finder and file associations
```bash
sed -r -e 's/^Exec=/\0'${HOME//\//\\\/}'\/subtitlecomposer\/bin\//' -e 's/^(Icon=).*$/\1'${HOME//\//\\\/}'\/subtitlecomposer\/share\/icons\/hicolor\/128x128\/apps\/subtitlecomposer.png/' $HOME/subtitlecomposer/share/applications/subtitlecomposer.desktop > $HOME/.local/share/applications/subtitlecomposer.desktop
```
