Requires plugin: **image_screenshot** (subfolder)

Requires: **PhantomJS** (installation instructions [below]
  (https://github.com/nylonee/hangupsbot/wiki/Image-Screenshot-Plugin#phantomjs-installation))

Get and post a screenshot of a user-provided URL or the default URL of the hangout. 

# Admin Commands

`/bot seturl <url>`
* Sets the default screenshot URL of a particular hangout.  

`/bot clearurl`  
* Clears the default screenshot URL of a particular hangout.

# User Command

`/bot screenshot [<url>]`
* Provide an arbitrary `<url>` to take a screenshot
* If no `<url>` is supplied, use the default screenshot URL (or reply with an error if no URL is set)

# PhantomJS Installation  

## Debian-based distros (e.g. Ubuntu 14.04)

`sudo apt-get install phantomjs`

# Building PhantomJS from Source (Advanced)

Note: It is not within the scope of this project to discuss and resolve build problems with 
  external libraries.

**Install dependencies**  

On Debian-based distro (tested on Ubuntu 14.04), run:  
```
sudo apt-get install build-essential g++ flex bison gperf ruby perl \
  libsqlite3-dev libfontconfig1-dev libicu-dev libfreetype6 libssl-dev \
  libpng-dev libjpeg-dev
```  

On Fedora-based distro (tested on CentOS 6), run:
```
sudo yum -y install gcc gcc-c++ make flex bison gperf ruby \  
  openssl-devel freetype-devel fontconfig-devel libicu-devel sqlite-devel \  
  libpng-devel libjpeg-devel
```  

**Install PhantomJS from source**

```
git clone git://github.com/ariya/phantomjs.git
cd phantomjs
git checkout 2.0
./build.sh
```
