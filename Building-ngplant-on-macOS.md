### Old version of the instructions

#### (kept here for historical purposes)

- Open terminal.

- Create temporary directory *~/tmp/ngplant*.

  ```bash
    $ mkdir -p ~/tmp/ngplant
    
    $ cd ~/tmp/ngplant
  ```

  - Get latest **ngplant** sources (**Mercurial** can be downloaded here: http://mercurial.selenic.com/).

    ```bash
    $ hg clone http://hg.code.sf.net/p/ngplant/code ngplant-latest
    ```

- Download **scons** tool. We will use **scons-local** package. It can be downloaded here: http://www.scons.org/download.php . At the time of this writing latest version of **scons-local** package is 2.3.0, so package to download is *scons-local-2.3.0.tar.gz* (http://prdownloads.sourceforge.net/scons/scons-local-2.3.0.tar.gz). Put downloaded package to *~/tmp/ngplant directory*.

- Download **wxWidgets** library sources. Go to http://wxwidgets.org/downloads/ and download latest development release of **wxWidgets** library. At the time of this writing latest version of **wxWidgets** is 2.9.5. We need to downloaded source archive with Unix line endings (https://sourceforge.net/projects/wxwindows/files/2.9.5/wxWidgets-2.9.5.tar.bz2/download). Put it to *~/tmp/ngplant* directory too.

- Download the following patch to *~/tmp/ngplant* directory:
  - http://ngplant.sourceforge.net/misc/ngplant-lion-build.patch

- List content of current directory (*~/tmp/ngplant*):

  ```bash
  $ ls
  ```

- Check that current directory contains the following files and directories:
  - *ngplant-latest*
  - *ngplant-lion-build.patch*
  - *scons-local-2.3.0.tar.gz*
  - *wxWidgets-2.9.5.tar.bz2*

- Unpack **wxWidgets** sources and apply the patch:

  ```bash
  $ bzcat wxWidgets-2.9.5.tar.bz2 | tar xvf -
  
  $ cd wxWidgets-2.9.5
  ```

- Configure and build **wxWidgets** library (this may take a while)

  ```bash
  $ mkdir build-cocoa
  
  $ cd build-cocoa
  
  $ CPPFLAGS=-I/Developer/SDKs/MacOSX10.7.sdk/usr/X11/include LDFLAGS=-L/Developer SDKs/MacOSX10.7.sdk/usr/X11/lib/ ../configure --enable-unicode --disable-debug --disable-shared --with-osx_cocoa --with-opengl --without-framework-carbon
  
  $ make
  ```

- Configure and build **ngplant**:

  ```bash
  $ cd ../../ngplant-latest
  
  $ tar xzvf ../scons-local-2.3.0.tar.gz
  
  $ patch -p1
  ```

