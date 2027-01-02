[GitHub - kprohith/emacs-wsl-config: Emacs running on WSL2 (Ubuntu 20.04) with a VCSrv serving the GUI.](https://github.com/kprohith/emacs-wsl-config?tab=readme-ov-file#install-emacs-271)

To install Emacs 27.1 in Ubuntu 20.04 you can

- use (double-click) the three batch scripts (.bat) from the [./install-emacs](https://github.com/kprohith/emacs-wsl-config/blob/main/install-emacs) folder
- or clone this repo in the Ubuntu terminal and run the shell scripts from the [./install-emacs](https://github.com/kprohith/emacs-wsl-config/blob/main/install-emacs) folder
- or run the following commands in the Ubuntu terminal

> Check out the commands run and especially the remarks below in any case.

1. Install all dependencies (taken from the [snap](https://github.com/alexmurray/emacs-snap/blob/master/snapcraft.yaml)):
    
    ```shell
    sudo apt update
    sudo apt install -y autoconf automake bsd-mailx dbus-x11 debhelper dpkg-dev \
        libacl1-dev libasound2-dev libdbus-1-dev libgif-dev libgnutls28-dev libgpm-dev \
        libgtk-3-dev libjansson-dev libjpeg-dev liblcms2-dev liblockfile-dev libm17n-dev \
        libncurses5-dev liboss4-salsa2 libotf-dev libpng-dev librsvg2-dev \
        libselinux1-dev libsystemd-dev libtiff-dev libxml2-dev libxpm-dev procps quilt \
        sharutils texinfo zlib1g-dev gvfs language-pack-en-base libasound2 libaspell15 \
        libasyncns0 libatk-bridge2.0-0 libatk1.0-0 libatspi2.0-0 libbrotli1 \
        libcairo-gobject2 libcairo2 libcanberra-gtk3-0 libcanberra-gtk3-module \
        libcanberra0 libcroco3 libdatrie1 libdb5.3 libdrm2 libegl1 libenchant1c2a \
        libepoxy0 libflac8 libfontconfig1 libfreetype6 libgbm1 libgdk-pixbuf2.0-0 \
        libgif7 libgl1 libglvnd0 libglx0 libgpm2 libgraphite2-3 libgstreamer-gl1.0-0 \
        libgstreamer-plugins-base1.0-0 libgstreamer1.0-0 libgtk-3-0 libgudev-1.0-0 \
        libharfbuzz-icu0 libharfbuzz0b libhyphen0 libice6 libicu66 libjansson4 \
        libjavascriptcoregtk-4.0-18 libjbig0 libjpeg-turbo8 liblcms2-2 liblockfile1 \
        libltdl7 libm17n-0 libnotify4 libnss-mdns libnss-myhostname libnss-systemd \
        libogg0 liborc-0.4-0 libotf0 libpango-1.0-0 libpangocairo-1.0-0 \
        libpangoft2-1.0-0 libpixman-1-0 libpng16-16 libpulse0 librsvg2-2 libsasl2-2 \
        libsecret-1-0 libsm6 libsndfile1 libsoup2.4-1 libssl1.1 libstdc++6 libtdb1 \
        libthai0 libtiff5 libvorbis0a libvorbisenc2 libvorbisfile3 libwayland-client0 \
        libwayland-cursor0 libwayland-egl1 libwayland-server0 libwebp6 libwebpdemux2 \
        libwoff1 libx11-6 libx11-xcb1 libxau6 libxcb-render0 libxcb-shm0 libxcb1 \
        libxcomposite1 libxcursor1 libxdamage1 libxdmcp6 libxext6 libxfixes3 libxi6 \
        libxinerama1 libxkbcommon0 libxml2 libxpm4 libxrandr2 libxrender1 libxslt1.1 \
        libyajl2
        
    ```
    
    There will be a dialog about the mail server configuration, just select `no configuration` to leave it as it is and confirm with OK (use TAB and RET to get through this).
    
    If you are on `Ubuntu 18.04` use the dependencies from [./install-emacs/ubuntu-18.04-dependencies.sh](https://github.com/kprohith/emacs-wsl-config/blob/main/install-emacs/ubuntu-18.04-dependencies.sh). In that case you will also have to modify the scripts (if you plan to use them) as the distribution is hardcoded into them to make sure to use the right distribution even it is not set as default.
    
2. Download and extract Emacs:
    
    ```shell
    cd ~
    wget https://ftp.gnu.org/pub/gnu/emacs/emacs-27.1.tar.gz
    tar -xzvf emacs-27.1.tar.gz
        
    ```
    
3. Configure and install Emacs: This Step will take a while and you are prompted to enter your password once.
    
    ```shell
    cd ~/emacs-27.1
    ./configure --with-cairo
    make
    sudo make install
    rm ~/emacs-27.1.tar.gz
        
    ```
    
    Keeps the directory where Emacs was cloned to in case any step fails (to clean or reinstall) or to be able to reconfigure.
    

To try out if Emacs is working just run it directly in the terminal with `emacs -nw`.

## Configure options

- --with-native-compilation=yes
  elispをネイティブバイナリにコンパイルして実行できる機能. `libgccjit`が必要
- --with-json
  JSON を高速に処理できるようになる。
-  `prefix=$HOME/app/emacs`
- --with-pgtk
  use GTK to support window systems other than X



```
./configure --with-native-compilation=yes --with-json --with-pgtk prefix=$HOME/.local/emacs --with-x-toolkit=no
```

```
checking for libXaw... configure: error: No X toolkit could be found.
If you are sure you want Emacs compiled without an X toolkit, pass
  --with-x-toolkit=no
to configure.  Otherwise, install the development libraries for the toolkit
that you want to use (e.g. Gtk+) and re-run configure.
```


```sh
/configure CC=/usr/bin/clang --without-x --with-ns --with-modules --with-json --with-native-compilation
```

[emacs\_install\_ubuntu.sh · master · Martin Slot / src\_installs · GitLab](https://gitlab.com/mslot/src_installs/-/blob/master/emacs_install_ubuntu.sh)
[emacs native compilation cannot find libgccjit library : r/emacs](https://www.reddit.com/r/emacs/comments/rojo7y/emacs_native_compilation_cannot_find_libgccjit/?rdt=50902)

```
`libjansson-dev libharfbuzz-dev libharfbuzz-bin imagemagick libmagickwand-dev`
gcc --vesion
gcc (Ubuntu 13.2.0-23ubuntu4) 13.2.0
Copyright (C) 2023 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.su

sudo apt install libgccjit-13-dev # gcc-11用のをいれる
sudo apt install -y libjansson-dev libharfbuzz-dev libharfbuzz-bin imagemagick libmagickwand-dev libgtk-3-dev  libxml2-dev libm17n-dev libmagickcore-dev
brew install texinfo gnutls pkg-config autoconf automake libtool
export CC="gcc-13"
./autogen.sh
##./configure --with-native-compilation -with-json --with-modules --with-harfbuzz --##with-compress-install \
##   --with-threads --with-included-regex --with-x-toolkit=lucid --wi  th-zlib --with-##jpeg --with-png --with-imagemagick --with-tiff --with-xpm --with-gnutls \
##     --with-xft --with-xml2 --with-mailutils
##
##
    ./configure --with-pgtk --with-json --with-native-compilation --with-jpeg --with-png --with-imagemagick --with-tiff --with-xpm --with-mailutils --without-pop --prefix=$HOME/.local/emacs

Configured for 'x86_64-pc-linux-gnu'.

  Where should the build process find the source code?    .
  What compiler should emacs be built with?               gcc-11 -g3 -O2
  Should Emacs use the GNU version of malloc?             no
    (The GNU allocators don't work with this system configuration.)
 
  Where should the build process find the source code?    .
  What compiler should emacs be built with?               gcc-11 -g3 -O2
  Should Emacs use the GNU version of malloc?             no
    (The GNU allocators don't work with this system configuration.)
  Should Emacs use a relocating allocator for buffers?    no
  Should Emacs use mmap(2) for buffer allocation?         no
  What window system should Emacs use?                    pgtk
  What toolkit should Emacs use?                          GTK3
  Where do we find X Windows header files?                Standard dirs
  Where do we find X Windows libraries?                   Standard dirs
  Does Emacs use -lXaw3d?                                 no
  Does Emacs use -lXpm?                                   no
  Does Emacs use -ljpeg?                                  yes
  Does Emacs use -ltiff?                                  yes
  Does Emacs use a gif library?                           yes -lgif
  Does Emacs use a png library?                           yes -lpng16 -lz
  Does Emacs use -lrsvg-2?                                yes
  Does Emacs use -lwebp?                                  no
  Does Emacs use -lsqlite3?                               no
  Does Emacs use cairo?                                   yes
  Does Emacs use -llcms2?                                 yes
  Does Emacs use imagemagick?                             yes
  Does Emacs use native APIs for images?                  no
  Does Emacs support sound?                               yes
  Does Emacs use -lgpm?                                   yes
  Does Emacs use -ldbus?                                  yes
  Does Emacs use -lgconf?                                 no
  Does Emacs use GSettings?                               yes
  Does Emacs use a file notification library?             yes -lglibc (inotify)
  Does Emacs use access control lists?                    yes -lacl
  Does Emacs use -lselinux?                               yes
  Does Emacs use -lgnutls?                                yes
  Does Emacs use -lxml2?                                  yes
  Does Emacs use -lfreetype?                              yes
  Does Emacs use HarfBuzz?                                yes
  Does Emacs use -lm17n-flt?
  Does Emacs use -lotf?                                   yes
  Does Emacs use -lxft?
  Does Emacs use -lsystemd?                               no
  Does Emacs use -ljansson?                               yes
  Does Emacs use -ltree-sitter?                           no
  Does Emacs use the GMP library?                         yes
  Does Emacs directly use zlib?                           yes
  Does Emacs have dynamic modules support?                yes
  Does Emacs use toolkit scroll bars?                     yes
  Does Emacs support Xwidgets?                            no
  Does Emacs have threading support in lisp?              yes
  Does Emacs support the portable dumper?                 yes
  Does Emacs support legacy unexec dumping?               no
  Which dumping strategy does Emacs use?                  pdumper
  Does Emacs have native lisp compiler?                   yes
  Does Emacs use version 2 of the X Input Extension?      no
  Does Emacs generate a smaller-size Japanese dictionary? no
make -j8
$ dpkg -L libgccjit-11-dev
/.
/usr
/usr/lib
/usr/lib/gcc
/usr/lib/gcc/x86_64-linux-gnu
/usr/lib/gcc/x86_64-linux-gnu/11
/usr/lib/gcc/x86_64-linux-gnu/11/include
/usr/lib/gcc/x86_64-linux-gnu/11/include/libgccjit++.h
/usr/lib/gcc/x86_64-linux-gnu/11/include/libgccjit.h
/usr/lib/x86_64-linux-gnu
/usr/share
/usr/share/doc
/usr/lib/gcc/x86_64-linux-gnu/11/libgccjit.so
/usr/share/doc/libgccjit-11-dev
```