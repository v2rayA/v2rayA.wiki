# 安装与使用

- [从软件源安装](#从软件源安装)
- [Docker方式](#Docker方式)
    - [docker-compose](#docker-compose)
    - [docker命令](#docker命令)
- [二进制文件、安装包](#二进制文件、安装包)
- [自行编译运行](#自行编译运行)
- [在NAS或路由器使用](#在NAS或路由器使用)
    - [daemon](#daemon)
    - [docker](#docker)
    - [通用方法](#通用方法)

## 从软件源安装

如下使用方法：

1. **使用apt-get安装**（debian、ubuntu）
  
   请确保已正确安装 v2ray-core

   我们提供了 Linux 下的一键安装脚本（在官方脚本基础上增加了ustc镜像源）：

   > 运行下面的指令下载并安装 V2Ray。当 yum 或 apt-get 可用的情况下，此脚本会自动安装 unzip 和 daemon。这两个组件是安装 V2Ray 的必要组件。如果你使用的系统不支持 yum 或 apt-get，请自行安装 unzip 和 daemon

   ```bash
   curl -L -s https://github.com/mzz2017/V2RayA/raw/master/install/go.sh | sudo -E bash -s - --source ustc
   ```
   
   准备完毕后：

   ```bash
   # add public key
   wget -qO - https://apt.v2raya.mzz.pub/key/public-key.asc | sudo apt-key add -

   # add V2RayA's repository
   sudo add-apt-repository 'deb https://apt.v2raya.mzz.pub/ v2raya main'
   sudo apt-get update

   # install V2RayA
   sudo apt-get install v2raya
   ```
   
   V2RayA服务端正常运行后，就可在[GUI demo](https://v2raya.mzz.pub)使用了（或[部署GUI](https://github.com/mzz2017/V2RayA#%E5%A6%82%E4%BD%95%E9%83%A8%E7%BD%B2GUI)）。
   
2. **使用yay/yaourt安装**（archlinux、manjaro）
  
   由于v2raya发布在AUR中，而pacman不支持AUR，因此建议使用主流的yay或yaourt作为替代方案

   ```bash
   # install yay
   sudo pacman -Sy yay
   ```

   当yay或yaourt可用时，可通过yay或yaourt安装v2raya

   ```bash
   # assume command yay is available
   yay v2raya
   ```

   V2RayA服务端正常运行后，就可在[GUI demo](https://v2raya.mzz.pub)使用了（或[部署GUI](https://github.com/mzz2017/V2RayA#%E5%A6%82%E4%BD%95%E9%83%A8%E7%BD%B2GUI)）。

## Docker方式

### docker-compose

拉取源码，使用 docker-compose 部署。

```bash
git clone --depth=1 https://github.com/mzz2017/V2RayA.git
cd V2RayA
docker-compose up -d --build
```
如果出现`ERROR: ...Connot start service...container...is not running`，尝试添加参数`-V`

### docker命令

仅使用 docker 命令部署。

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

如果你使用MacOSX或其他不支持host模式的环境，在该情况下无法使用全局透明代理，docker命令会略有不同：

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
部署完毕后，在[GUI demo](https://v2raya.mzz.pub)使用（或[部署GUI](https://github.com/mzz2017/V2RayA#%E5%A6%82%E4%BD%95%E9%83%A8%E7%BD%B2GUI)）。



## 二进制文件、安装包

请确保已正确安装 v2ray-core

我们提供了 Linux 下的一键安装脚本（在官方脚本基础上增加了ustc镜像源）：

> 运行下面的指令下载并安装 V2Ray。当 yum 或 apt-get 可用的情况下，此脚本会自动安装 unzip 和 daemon。这两个组件是安装 V2Ray 的必要组件。如果你使用的系统不支持 yum 或 apt-get，请自行安装 unzip 和 daemon

```bash
curl -L -s https://github.com/mzz2017/V2RayA/raw/master/install/go.sh | sudo -E bash -s - --source ustc
```

准备完毕后，可下载[Releases](https://github.com/mzz2017/V2RayA/releases)中的二进制文件启动V2RayA服务端，或下载安装包进行安装。

V2RayA服务端正常运行后，就可在[GUI demo](https://v2raya.mzz.pub)使用了（或[部署GUI](https://github.com/mzz2017/V2RayA#%E5%A6%82%E4%BD%95%E9%83%A8%E7%BD%B2GUI)）。

## 自行编译运行

当然，你也可以选择拉取源码，**编译为二进制文件运行**：

该方法同样需要正确安装v2ray-core，详情见上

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

注意，尽管 golang 具有交叉编译的特性，但由于项目使用了大量 linux commands，导致该方法仍然不支持 windows。若想在 windows 体验，可尝试借助 Docker 或 WSL。

## 在NAS或路由器使用

分为以下几种情况：

### daemon

v2ray能够以daemon存在即在正确安装v2ray后，使用下述命令之一能够得到正确的反馈：

```bash
# if systemctl is available
systemctl status v2ray
# else if service is available
service v2ray status
```

那么可从软件源安装，或下载[releases](https://github.com/mzz2017/V2RayA/releases)中的对应安装包进行安装。

### docker

若v2ray能够运行于docker，则可参照[Docker方式](#Docker方式)使用

### 通用方法

1. 请自行安装v2ray，并确保v2ray、v2ctl均被包含在PATH中，否则请将上述文件放于`echo $PATH`中的任一目录下。

2. 下载[releases](https://github.com/mzz2017/V2RayA/releases)中最新版本的对应CPU架构的二进制文件，或自行使用golang交叉编译。

3. 使用参数`--config=V2RAYA_CONFIG_PATH --mode=common`启动V2RayA服务端，参数含义可执行`--help`查看。

   请将上述V2RAYA_CONFIG_PATH替换为一个可读写的，并且你喜欢的路径。