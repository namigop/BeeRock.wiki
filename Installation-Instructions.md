# Steps to install BeeRock


## Windows

1. Go the Releases page and download the latest (*.zip) release
2. Extract the zip file anywhere you want
3. Run BeeRock.exe (that's it.)

Note: Windows doesn't like unsigned executables downloaded over the internet.  You will likely get a scary warning screen when you run the executable.  You can ignore it by clicking "Run Anyway" or alternatively, you can download the source and build it yourself (here's the steps on [how to build](https://github.com/namigop/BeeRock/wiki/How-to-build-BeeRock) it)

Also, Windows Firewall will block BeeRock from opening a port for the mock service to run on.  In the dialog that Windows pops up, click "Allow Access" to get that sorted out


## macOS

1. Go the Releases page and download the latest (*.zip) release
2. Extract the zip file anywhere you want

Note: MacOS doesn't like unsigned apps downloaded over the internet.  You will likely likely not be able to run _BeeRock.app_ and will get a message about the file being "corrupted".  You can run the following to fix it

`xattr -cr /path/to/BeeRock.app`


Alternatively, you can download the source and build it yourself (here's the instruction on [how to build](https://github.com/namigop/BeeRock/wiki/How-to-build-BeeRock) it)

3. Run BeeRock.app

## Linux
1. Go the Releases page and download the latest (*.zip) release
2. Extract the zip file anywhere you want
3. Run BeeRock

Note: I do not have a linux machine and have not tested the above steps. Sorry about that.