- [Install from apt-source or AUR](#Install-from-apt-source-or-AUR)
    - [debian/ubuntu](#debianubuntu)
    - [archlinux/manjaro](#archlinuxmanjaro)
- [Docker](#Docker)
    - [docker](#docker)
- [Binary file and installation package](#Binary-file-and-installation-package)
- [Compile and run](#Compile-and-run)
- [Using on NAS or router](#Using-on-NAS-or-router)
    - [daemon](#daemon)
    - [docker](#docker)
    - [universal approach](#universal-approach)
    - [openwrt](#openwrt)
- [Configurable Environment Variables](#Configurable-Environment-Variables)

## Install from apt-source or AUR

### debian/ubuntu

Please make sure v2ray-core has been installed correctly.

We provide a script to install on Linux:

> Run the following command to install V2Ray. If yum or apt is available, the script will install unzip and daemon / systemd. They are required to run V2Ray as a service. You need to install them manually if your Linux system doesn't support yum or apt.

```bash
# download script
curl -O https://cdn.jsdelivr.net/gh/v2rayA/v2rayA@master/install/go.sh

# install v2ray-core from jsdelivr
sudo bash go.sh
```

After the ready：

```bash
# add public key
wget -qO - https://apt.v2raya.mzz.pub/key/public-key.asc | sudo apt-key add -

# add V2RayA's repository
echo "deb https://apt.v2raya.mzz.pub/ v2raya main" | sudo tee /etc/apt/sources.list.d/v2raya.list
sudo apt update

# install V2RayA
sudo apt install v2raya

# start v2raya
systemctl start v2raya
```

With V2RayA service running, visit the port 2017 to enjoy it (such as http://localhost:2017).

### archlinux/manjaro

v2raya has been released in AUR:

```bash
# install v2ray
sudo pacman -Sy v2ray

# install v2raya
git clone https://aur.archlinux.org/v2raya.git /tmp/v2raya
cd /tmp/v2raya
makepkg -si

# start v2raya
systemctl start v2raya
```

If it fails when running makepkg, run `sudo pacman -S base-devel` and try again.

If you install v2raya from archlinuxcn, run `systemctl enable --now v2raya` after installation.

With V2RayA service running, visit the port 2017 to enjoy it (such as http://localhost:2017).

## Docker

### docker

Deploy using docker command.

```bash
# run v2raya
docker run -d \
	--restart=always \
	--privileged \
	--network=host \
	--name v2raya \
	-e V2RAYA_ADDRESS=0.0.0.0:2017 \
        -v /lib/modules:/lib/modules \
	-v /etc/resolv.conf:/etc/resolv.conf \
	-v /etc/v2raya:/etc/v2raya \
	mzz2017/v2raya
```

With V2RayA service running, visit the port 2017 to enjoy it (such as http://localhost:2017).

---

If you're using MacOSX or other environment does not support host mode, you **can not use "transparent proxy" in this case**, docker command will be slightly different:

```bash
# run v2raya
docker run -d \
	-p 2017:2017 \
	-p 20170-20172:20170-20172 \
	--restart=always \
	--name v2raya \
	-v /etc/v2raya:/etc/v2raya \
	mzz2017/v2raya
```
With V2RayA service running, visit the port 2017 to enjoy it (such as http://localhost:2017).

## Binary file and installation package

Please make sure v2ray-core has been installed correctly.

We provide a script to install on Linux:

> Run the following command to install V2Ray. If yum or apt is available, the script will install unzip and daemon / systemd. They are required to run V2Ray as a service. You need to install them manually if your Linux system doesn't support yum or apt.

```bash
# download script
curl -O https://cdn.jsdelivr.net/gh/v2rayA/v2rayA@master/install/go.sh
# install v2ray-core from jsdelivr
sudo bash go.sh
```

After preparation, you can download the binary file in [Releases](https://github.com/v2rayA/V2RayA/releases) to start the V2RayA service, or download the installation package for installation.

With V2RayA service running, visit the port 2017 to enjoy it (such as http://localhost:2017).

## Compile and run

You can also choose to pull the source code, compile and run as a binary file:

This method also requires the correct installation of v2ray-core, see above for details.

```bash
git clone https://github.com/v2rayA/V2RayA.git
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

Then you can download the installation package in [releases](https://github.com/v2rayA/V2RayA/releases) and install.

### docker

If docker is available, you can refer to [Docker method](#Docker).

### universal approach

1. Please install v2ray by yourself and make sure that v2ray and v2ctl are both included in the PATH, otherwise please place the above files in any directory of `echo $PATH`.

2. Download the latest version binary file corresponding to the CPU architecture in [releases](https://github.com/v2rayA/V2RayA/releases), or cross compile yourself.

3. Start V2rayA service with arguments`--config=V2RAYA_CONFIG_PATH --mode=universal`. The meaning of the above arguments can be found with `v2raya --help`.

   Replace the above V2RAYA_CONFIG_PATH with a path that you have permission to read and write, and you like.

### openwrt

[openwrt](openwrt)

## Configurable Environment Variables

`V2RAYA_ADDRESS`: Listening address (default "0.0.0.0:2017")

`V2RAYA_CONFIG`: v2rayA configure directory (default "/etc/v2raya")

`V2RAYA_V2RAY_BIN`: Executable v2ray binary path. Auto-detect if put it empty.

`V2RAYA_V2RAY_CONFDIR`: Additional v2ray config directory, files in it will be combined with config generated by v2rayA

`V2RAYA_WEBDIR`: v2rayA web files directory (default "/etc/v2raya/web")

`V2RAYA_PLUGINLISTENPORT`: Plugin outbound port (default 32346)

`V2RAYA_FORCE_IPV6_ON`: force turn ipv6 support on

`V2RAYA_PASSCHECKROOT`: Skip privilege checking. Use it only when you cannot start v2raya but confirm you have root privilege

`V2RAYA_VERBOSE`: Detailed log mixing the log of v2rayA and v2ray-core

`V2RAYA_RESET_PASSWORD`: Reset password