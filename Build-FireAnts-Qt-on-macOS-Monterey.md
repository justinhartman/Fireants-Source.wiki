For those wanting to attempt a build here's the steps taken to get this version built on Monterey.

> The commands that follow assume you have installed every single package dependency from [/doc/build-osx.md](https://github.com/justinhartman/Fireants-Source/blob/main/doc/build-osx.md)

## Clone this repo

As these changes are not in the upstream repo yet you will need to clone this one in order to get the changes to make this build possible.

```shell
git clone https://github.com/justinhartman/Fireants-Source
```

## Remove Qt6 if you have it and install Qt5.

```bash
brew uninstall qt
brew install qt5
```

## Install openssl 1.0 as it is no longer supported

```shell
brew install rbenv/tap/openssl@1.0
```

## Install Berkley DB 6.2

You need to install MacPorts here: <https://www.macports.org/install.php> as Homebrew does not have Berkley DB 6.2. Alternatively you need to compile Berkley by yourself. If you choose to compile yourself you need to follow the details in the [doc/build-unix.md](https://github.com/justinhartman/Fireants-Source/blob/main/doc/build-unix.md#berkeley-db) file.

```shell
# Install Berkley DB 6.2 from MacPorts
sudo port install db62
```

## Now you can configure and build...

```shell
./configure --with-gui=qt5 --disable-gui-tests --disable-tests --disable-bench --no-recursion
make
make deploy
```