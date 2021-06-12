## Instructions for macOS 10.9 and above

(Actually tested under macOS Big Sur 11.5 Beta on 20210612)

### Make sure you have a working compiling environment

You have two options:
1. Install XCode. You can get it here: https://developer.apple.com/xcode/resources/ or from the App Store: https://apps.apple.com/pt/app/xcode/id497799835?l=en&mt=12
2. Install the Command Line Tools for Xcode. If you have a registered Developer ID, you can get it from here: https://developer.apple.com/download/all/?q=xcode (note that XCode will also installs these as well)

### Install Homebrew (if you don't have it)

It's far easier to keep packages up to date if you use [Homebrew](https://brew.sh) — it will automatically handle dependencies, keep everything up to date with the latest versions, apply patches so that packages run under macOS (if needed), etc.

You *can* simply download those packages without Homebrew (see below for the old version of the instructions), but it's far easier to do it with Homebrew; also, it ensures that everything is correctly installed, in a standard way, in the directories that the compiler/linker expects things to be.

At the time of writing, to install Homebrew, you would just open Terminal and type the following:
```bash
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Check https://brew.sh to make sure that there are not any additional instructions (or changes on the command line).

That's it; the downloaded script will ask a few questions and install itself. If all went well, you can test it out with:
```bash
$ brew --version
Homebrew 3.1.12-13-gc9fdecc
Homebrew/homebrew-core (git revision 2e25c708a3; last commit 2021-06-12)
Homebrew/homebrew-cask (git revision 160ae337ac; last commit 2021-06-12)
```

(obviously all the version numbers, revision values and commit dates will be completely different)

Homebrew can be used on several macOS versions (including the current macOS Big Sur Beta branch) and is available for both Intel and Apple Silicon architectures. You can also use it as a package manager for many Linux distributions.

### Install dependencies

Use the `brew` command to install the following:

```bash
$ brew install scons wxmac freeglut pyenv pyenv-virtualenv pyenv-virtualenvwrapper pyenv-which-ext glew libpng libjpeg
```

Note that, depending on your environment, Homebrew _may_ install a _lot_ more packages in order to satisfy those.

Also note that **ngPlant** includes an obsolete and outdated Lua package; newer ones (available from Homebrew as well) will _not_ work with extensive rewriting. If you already have Lua installed from another source, _don't_ use it — the macOS configuration file for **ngPlant** will attempt to use the included Lua by default, which is _known_ to work.

### Clone this repository

- Go to the `Developer` directory:
  ```bash
  $ cd ~/Developer~
  ```
- Clone it from GitHub:
  ```bash
  $ git clone https://github.com/stager13/ngplant.git
  ```
  __**Note 1:**__ Apple includes a reasonably recent version of `git` with macOS; if you wish to run the latest of the latest, since you now have Homebrew installed, you can get it simply with the `brew install git` command

  __**Note 2:**__ The version of **ngPlant** in SourceForge is _not_ being updated any longer; if you prefer to use Mercurial (as described on the old instructions), you may try to use the [Git plugin for Mercurial](https://hg-git.github.io/)

### Compile `ngPlant`

```bash
$ cd ngplant
$ scons ngplant config=macos
```

Depending on your hardware, this should take 1-5 minutes. You may safely disregard all the many deprecation warnings (it'll still compile). The main application, `ngplant`, if everything finishes correctly, will be under `~/Developer/ngplant/ngplant`.

#### Notes
1. If you need to make any changes to your configuration, try to keep those changes to `~/Developer/ngplant/config/macos.py`.

2. If something goes wrong with the compilation, and you need to restart from scratch (cleaning up all executables, object files, and archive files/libraries), you can use:
  ```bash
  $ scons ngplant config=macos -c
  ```
  This should give you the same clean environment as you started with.

3. At the time of writing (20210612), Homebrew had a _serious_ bug on the formula that creates the necessary symbolic links for `wxWidgets`. I've posted a [temporary workaround on GitHub](https://github.com/wxMaxima-developers/wxmaxima/issues/1441#issuecomment-859973652); I'm expecting that this gets shortly addressed and fixed (when that happens, it's possible that my workaround is not accessible any longer — a good sign!).

### Create a `.DMG` installation package

This is an optional step, but I found that it fixes a lot of issues. You _can_ run `~/Developer/ngplant/ngplant` directly, but it will lack some of the functionality (for some unknown reason).

The recommended way is to install it as a 'normal' macOS application, and there is an included script for that on `~/Developer/ngplant/devtools/macosx/mkdmg.sh`. So do the following:
```bash
$ cd ~/Downloads
$ ~/Developer/ngplant/devtools/macosx/mkdmg.sh ~/Developer/ngplant/
```

Now go to the Finder, and under the Downloads folder you should have a DMG image with an application inside that you can install as usual.

Note that, on Retina displays, the application might look blurry. Theoretically, adding
```xml
<key>NSPrincipalClass</key>
<string>NSApplication</string>
```
to `~/Developer/ngplant/devtools/macosx/Info.plist` should fix this, but if you have trouble with the display resolution, remove those two lines, delete the `ngPlant` application, and create the `DMG` image again, running the above commands, and just install the application again, as usual. See how the changes look now.

## Old version of the instructions

#### (kept here for historical purposes)

__**Note:**__ The instructions below were part of the original package, at a time where Homebrew was not so popular, and `ngPlant` was still maintained at SourceForge. The actual version numbers will very likely be outdated, and, worse than that, the recommended patches to get the required libraries to build will almost certainly not work any longer. Therefore, _caveat utilitor_. Nevertheless, in some scenarios — such as running on a Mac using macOS below 10.9 — these old instructions might still be useful for someone, and they're reproduced below:

### Instructions to build `ngPlant` before macOS 10.9 and/or without Homebrew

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

- Download **scons** tool. We will use **scons-local** package. It can be downloaded here: http://www.scons.org/download.php . At the time of this writing (2015) latest version of **scons-local** package is 2.3.0, so package to download is *scons-local-2.3.0.tar.gz* (http://prdownloads.sourceforge.net/scons/scons-local-2.3.0.tar.gz). Put downloaded package to *~/tmp/ngplant directory*.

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

