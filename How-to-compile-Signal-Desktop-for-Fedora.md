# How to build the Signal Messenger desktop client from source

**This procedure will likely work on Fedora 31, 32, and 33, but not earlier versions of Fedora, or any version of RHEL/OL/CentOS.**

The reason Signal Desktop can not be built on RHEL, Oracle Linux, or CentOS earlier versions of Fedora is _(as I understand it. I could have misunderstood)_ due to the fact that the Signal people (frustratingly) statically link some of the sqlcipher and OpenSSL libraries (possibly to ensure the latest version is used). So the build may fail if those libraries are not just the right version, and even if the source builds in such a case, the application may crash immediately after starting. Hopefully the Signal developers come up with a better way to ensure all the application's components are current and secure without breaking all non-Ubuntu builds. O_o 

### Install build kit package group, and other compile and build tools 

`sudo dnf groupinstall 'Development Tools'sudo dnf install g++`

### Install nvm (node Version Manager): 

`curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh | bash `

### Install npm version 12.13.0 

`nvm install 12.13.0nvm use 12.13.0`


### Clone the Signal messenger desktop client repository

`mkdir -p repos/signal/cd repos/signal/git clone https://github.com/signalapp/Signal-Desktop.gitcd Signal-Desktop/ `	 


### Edit the package.json file to tell Yarn to build an appimage package

Open package.json with your favourite editor. 

Locate the 'target' parameter at around line 316. It will likely be set to 'deb' as Ubuntu is the only Linux platform that the Signal people make official builds for. Change it to "Appimage". You may also be able to set this to "rpm", though I was not able to successfully get it to build an RPM when I first tried that. I did not try very hard, as appimage works well in this particular case. 

`331       "target": [`

`332         "Appimage"`

`333       ],`

### Start the build procedure with Yarn

`yarn install --frozen-lockfileyarn gruntyarn generateyarn build-release` 

When the build process is finally complete (and if it is successful, of course) an appimage package will be in the ../release/ subdirectory. 


Move the appimage package to a good location, like somewhere in your home directory. Then you can make a KDE or Gnome launcher _(or one for whatever desktop you use)_ that points to that appimage package. Click the new launcher icon to run Signal. Done!  :)

 


***

_Sources:_

_https://www.andreafortuna.org/2019/03/27/how-to-build-signal-desktop-on-linux/_

_https://github.com/signalapp/Signal-Desktop/issues/2634_