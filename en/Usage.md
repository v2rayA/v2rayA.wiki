- [Install from apt-source or AUR](#Install-from-apt-source-or-AUR)
    - [debian/ubuntu](#debianubuntu)
    - [archlinux/manjaro](#archlinuxmanjaro)
- [Docker](#Docker)
    - [docker-compose](#docker-compose)
    - [docker](#docker)
- [Binary file and installation package](#Binary-file-and-installation-package)
- [Compile and run](#Compile-and-run)
- [Using on NAS or router](#Using-on-NAS-or-router)
    - [daemon](#daemon)
    - [docker](#docker)
    - [universal approach](#universal-approach)

## Install from apt-source or AUR

### debian/ubuntu

Please make sure v2ray-core has been installed correctly.

We provide a script to install on Linux:

> Run the following command to install V2Ray. If yum or apt is available, the script will install unzip and daemon / systemd. They are required to run V2Ray as a service. You need to install them manually if your Linux system doesn't support yum or apt.

```bash
# download script
curl -O https://cdn.jsdelivr.net/gh/mzz2017/V2RayA@0.6.7.1/install/go.sh
# install v2ray-core from jsdelivr
sudo bash go.sh --source jsdelivr
```

After the ready：

```bash
# add public key
wget -qO - https://apt.v2raya.mzz.pub/key/public-key.asc | sudo apt-key add -

# add V2RayA's repository
sudo add-apt-repository 'deb https://apt.v2raya.mzz.pub/ v2raya main'
sudo apt-get update

# install V2RayA
sudo apt-get install v2raya
```

With V2RayA service running, visit [GUI demo](https://v2raya.mzz.pub) to enjoy it (or [deploy GUI](https://github.com/mzz2017/V2RayA/wiki/Deploy-GUI)).

### archlinux/manjaro

v2raya has been released in AUR, but pacman cannot install software from AUR. So it is recommended to use mainstream yay or yaourt:

```bash
# install yay
sudo pacman -Sy yay
```

When yay or yaourt is available, v2raya can be installed conveniently.

```bash
# assume command yay is available
yay v2raya
```

With V2RayA service running, visit [GUI demo](https://v2raya.mzz.pub) to enjoy it (or [deploy GUI](https://github.com/mzz2017/V2RayA/wiki/Deploy-GUI)).

## Docker

### docker-compose

Pull the source code and deploy using docker-compose.

```bash
git clone --depth=1 https://github.com/mzz2017/V2RayA.git
cd V2RayA
docker-compose up -d --build
```
If prompted `ERROR: ...Connot start service...container...is not running`, try adding argument`-V`

### docker

Deploy using docker command.

```bash
# pull stable version of v2raya
docker pull mzz2017/v2raya:stable
# pull latest version of v2ray
docker pull v2fly/v2fly-core

# create volume to share data
docker volume create v2raya_shared-data

# run v2raya
docker run -d \
	--restart=always \
	--privileged \
	--network=host \
	-v v2raya_shared-data:/etc/v2ray \
	--name v2raya_backend \
	mzz2017/v2raya:stable

# run v2ray
docker run -d \
	--restart=always \
	--privileged \
	--network=host \
	--pid=container:v2raya_backend \
	-v v2raya_shared-data:/etc/v2ray \
	--env V2RAY_LOCATION_ASSET=/etc/v2ray \
	--name v2raya_v2ray \
	v2fly/v2fly-core \
	sh -c "cp -rfu /usr/bin/v2ray/* /etc/v2ray/ && v2ray -config=/etc/v2ray/config.json"
```

If you're using MacOSX or other environment does not support host mode, you can not use "transparent proxy" in this case, docker command will be slightly different:

```bash
# pull stable version of v2raya
docker pull mzz2017/v2raya:stable
# pull latest version of v2ray
docker pull v2fly/v2fly-core

# create volume to share data
docker volume create v2raya_shared-data

# run v2raya
docker run -d \
    -p 2017:2017 \
    -p 20170-20172:20170-20172 \
    -p 12345:12345 \
    --restart=always \
    --privileged \
    -v v2raya_shared-data:/etc/v2ray \
    --name v2raya_backend \
    mzz2017/v2raya:stable
    
# run v2ray
docker run -d \
    --restart=always \
    --privileged \
    --pid=container:v2raya_backend \
    --network=container:v2raya_backend \
    -v v2raya_shared-data:/etc/v2ray \
    --env V2RAY_LOCATION_ASSET=/etc/v2ray \
    --name v2raya_v2ray \
    v2fly/v2fly-core \
    /bin/sh -c "cp -rfu /usr/bin/v2ray/* /etc/v2ray/ && v2ray -config=/etc/v2ray/config.json"
```
After deployment, visit [GUI demo](https://v2raya.mzz.pub) to enjoy it (or [deploy GUI](https://github.com/mzz2017/V2RayA/wiki/Deploy-GUI)).

## Binary file and installation package

Please make sure v2ray-core has been installed correctly.

We provide a script to install on Linux:

> Run the following command to install V2Ray. If yum or apt is available, the script will install unzip and daemon / systemd. They are required to run V2Ray as a service. You need to install them manually if your Linux system doesn't support yum or apt.

```bash
# download script
curl -O https://cdn.jsdelivr.net/gh/mzz2017/V2RayA@0.6.7.1/install/go.sh
# install v2ray-core from jsdelivr
sudo bash go.sh --source jsdelivr
```

After preparation, you can download the binary file in [Releases](https://github.com/mzz2017/V2RayA/releases) to start the V2RayA service, or download the installation package for installation.

With V2RayA service running, visit [GUI demo](https://v2raya.mzz.pub) to enjoy it (or [deploy GUI](https://github.com/mzz2017/V2RayA/wiki/Deploy-GUI)).

## Compile and run

You can also choose to pull the source code, compile and run as a binary file:

This method also requires the correct installation of v2ray-core, see above for details.

```bash
git clone https://github.com/mzz2017/V2RayA.git
cd V2RayA/service
# set goproxy.io as the proxy of go modules
export GOPROXY=https://goproxy.io
# compile
go build -o v2raya
# run
sudo ./v2raya
```

Note that despite the cross-compilation feature of golang, this method still does not support windows because V2rayA uses a lot of linux commands. For windows experience, try Docker or WSL maybe.

## Using on NAS or router

Divided into the following situations:

### daemon

v2ray can exist as a daemon, that is, with correct installation of v2ray-core, you can get correct feedback by using one of the following commands:

```bash
# if systemctl is available
systemctl status v2ray
# else if service is available
service v2ray status
```

Then you can download the installation package in [releases](https://github.com/mzz2017/V2RayA/releases) and install.

### docker

If docker is available, you can refer to [Docker method](#Docker).

### universal approach

1. Please install v2ray by yourself and make sure that v2ray and v2ctl are both included in the PATH, otherwise please place the above files in any directory of `echo $PATH`.

2. Download the latest version binary file corresponding to the CPU architecture in [releases](https://github.com/mzz2017/V2RayA/releases), or cross compile yourself.

3. Start V2rayA service with arguments`--config=V2RAYA_CONFIG_PATH --mode=common`. The meaning of the above arguments can be found with `v2raya --help`.

   Replace the above V2RAYA_CONFIG_PATH with a path that you have permission to read and write, and you like.