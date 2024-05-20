## 1) Download build scripts

```
sudo apt -y install git wget curl build-essential

wget https://github.com/Secretchronicles/TSC/releases/download/v2.1.0/build-deb.zip

wget https://github.com/Secretchronicles/TSC/releases/download/v2.1.0/build-deb-noble.zip

## 2) Edit control file for architecture

unzip build-deb-noble.zip

nano -c noble/amd64/tsc_2.1.0/DEBIAN/control
```
At noble directory, there are currently directories for architechtures amd64/arm64/s390x
At that `control` textfile, change architecture to what you are currently running, like i386, or anything else:
```
Architecture: amd64
```
## 3) Edit control file for correct version of dependencies

In `control` file:
```
Depends: libboost-chrono1.83.0, libboost-filesystem1.83.0
```
Check that there is listed correct version of dependencies, and update version numbers:
```
dpkg -l | grep libboost-chrono
```
## Edit

At bottom, change text `It was compiled from commit 3ae9377` 
to your newest short commit from https://github.com/Secretchronicles/TSC/commits/devel/
```
git clone https://github.com/Secretchronicles/TSC

cd TSC

./install-build-dependencies.sh

../noble/amd64
```



