- Open terminal.

- Install mercurial.

  ```bash
  $ sudo apt-get install mercurial
  ```

- Install scons.

  ```bash
  $ sudo apt-get install scons
  ```

- Install essential build tools.

  ```bash
  $ sudo apt-get install build-essential
  ```

- Install MESA development package:

  ```bash
  $ sudo apt-get install libgl1-mesa-dev
  ```

- Install Mesa GLU package:

  ```bash
  $ sudo apt-get install libglu1-mesa-dev
  ```

- Install FreeGLUT package:

  ```bash
  $ sudo apt-get install freeglut3-dev
  ```

- Install libpng development package:

  ```bash
  $ sudo apt-get install libpng12-dev
  ```

- Install libjpeg development package:

  ```bash
  $ sudo apt-get install libjpeg62-dev
  ```

- Install Lua development package:

  ```bash
  $ sudo apt-get install liblua5.1-0-dev
  ```

- Install WxWidgets library:

  ```bash
  $ sudo apt-get install libwxgtk2.8-dev
  ```

- Create temporary directory *~/tmp/ngplant*.

  ```bash
  $ mkdir -p ~/tmp/ngplant
  $ cd ~/tmp/ngplant
  ```

  

- Download latest ngplant sources:

  ```bash
  $ hg clone http://hg.code.sf.net/p/ngplant/code ngplant
  ```

- Compile ngplant:

  ```bash
  $ cd ngplant
  $ scons
  ```

  

