You can use RoutingA to write routing, which is a v2ray routing markup language that can be compiled into json format supported by v2ray-core.

V2RayA可使用RoutingA书写路由，这是一种v2ray路由标记语言，它可被编译为v2ray-core所支持的json格式。

## example

```bash
# customize inbound. we support http, socks
# 自定义inbound，支持http, socks
inbound:httpauthin=http(address: 0.0.0.0, port: 1080, user: user1, pass: user1pass, user:user2, pass:user2pass)
inbound:socksauthin=socks(address: 0.0.0.0, port: 3080, user: 123, pass: 123)

# customize outbound. we support http,socks,freedom
# 自定义outbounds，支持http, socks, freedom
outbound:httpout=http(address: 127.0.0.1, port: 8080, user: 'my-username', pass: 'my-password')
outbound:socksout=socks(address: 127.0.0.1, port: 10800, user: "my-username", pass: "my-password")
outbound:special=freedom(domainStrategy: AsIs, redirect: "127.0.0.1:3366", userLevel: 0)

# set default outbound. unsetting it means proxy
# 设置默认outbound，不设置则默认为proxy
default: httpout

# proxy, block and direct are preset outbounds
# 预设三个outbounds: proxy, block, direct

# domain rule
# 域名规则
domain(domain: v2raya.mzz.pub) -> socksout
domain(full: dns.google) -> proxy
domain(contains: facebook) -> proxy
domain(regexp: \.goo.*\.com$) -> proxy
domain(geosite: category-ads) -> block
# target IP rule
# 目的IP规则
ip(127.0.0.1) -> direct
ip(192.168.0.0/16) -> direct
ip(geoip: private) -> direct

# source IP rule
# 源IP规则
source(192.168.0.0/24) -> proxy
source(192.168.50.0/24) -> direct

# multiple domains
# 多域名规则
domain(contains: google, domain: www.twitter.com, domain: mzz.pub) -> proxy
# multiple IPs
# 多IP规则
ip(1.2.3.4, 9.9.9.9, 223.5.5.5) -> direct
source(192.168.0.6, 192.168.0.10, 192.168.0.15) -> direct

# AND rule
# 同时满足规则
ip(geoip:cn) && port(80) && user(mzz2017@tuta.io) -> direct
ip(8.8.8.8) && network(tcp, udp) && port(1-1023, 8443) -> proxy
ip(1.1.1.1) && protocol(http) && source(10.0.0.1, 172.20.0.0/16) -> direct
```

Check the [*[V2Ray-Routing]*](https://www.v2ray.com/en/configuration/routing.html) for related concepts.

更多概念请查看 [*[V2Ray-Routing]*](https://www.v2ray.com/chapter_02/03_routing.html)

+ quotes can be omitted, except when special characters are included like `,`  `'` `"` and  `)`
+ not support escape character `\`
+ routing rules written earlier will be matched earlier
+ 引号可省略，但包含特殊符号时不可省，如 `,`  `'` `"` 和  `)`
+ 暂不支持转义字符 `\`
+ 越早书写的路由规则将被优先匹配

## a practical example

This example shows you how to use [nondanee/UnblockNeteaseMusic](https://github.com/nondanee/UnblockNeteaseMusic) to unblock "gray songs" of NeteaseMusic.

1. First, download the [certificate](https://cdn.jsdelivr.net/gh/nondanee/UnblockNeteaseMusic@latest/ca.crt) provided by the author of nondanee/UnblockNeteaseMusic.

2. Then, trust this certificate. The method to do this depends on what Linux you use and, just google it. [[manjaro]](https://forum.manjaro.org/t/where-to-place-self-signed-certificate-for-transparent-proxy-when-running-yaourt/35739) [[ubuntu]](https://superuser.com/questions/437330/how-do-you-add-a-certificate-authority-ca-to-ubuntu)

   If you want to make it also works on apple devices in LAN, open [certificate](https://cdn.jsdelivr.net/gh/nondanee/UnblockNeteaseMusic@latest/ca.crt) in Safari and install it in Settings-General-Profile(设置-通用-描述文件). After that, trust the certificate in Settings-General-About-Certificate Trust Settings(设置-通用-关于本机-证书信任设置).

   ~~Android devices need to modify the network setting you connect (such as WLAN and APN) and set proxy to port 20172. Or if you have root privileges, you can try adding the certificate to **SYSTEM** root cert list (not USER one) [UnblockNeteaseMusic#423](https://github.com/nondanee/UnblockNeteaseMusic/issues/423#issuecomment-596621392)~~

   Fortunately, no additional operations need to do for Android devices.

3. Setup nondanee/unblockneteasemusic:

   ```bash
   docker run -d -p 18080:8080 --restart always --name unblock nondanee/unblockneteasemusic -p 8080:8081 -e https://music.163.com
   ```

4. Setup RoutingA:

   **based on "Proxy except CN Sites"**（基于大陆白名单模式）：
   ```bash
   outbound: unblockneteasemusic = http(address:"127.0.0.1", port:"18080")

   default: proxy

   domain(domain:music.126.net)->direct
   # The next line is for android devices, remove it if you don't use android because it may affects the song-listening record.
   domain(regexp:clientlog\d*.music.163.com)->block
   domain(domain:music.163.com,domain:mam.netease.com,domain:hz.netease.com,full: api.iplay.163.com) && source(172.16.0.0/12)->direct
   domain(domain:music.163.com,domain:mam.netease.com,domain:hz.netease.com,full: api.iplay.163.com)->unblockneteasemusic
   ip(39.105.63.80/32,47.100.127.239/32,118.24.63.156/32,193.112.159.225/32,59.111.128.0/17,115.236.112.0/20,223.252.192.0/19,101.71.154.241/32) && source(172.16.0.0/12)->direct
   ip(39.105.63.80/32,47.100.127.239/32,118.24.63.156/32,193.112.159.225/32,59.111.128.0/17,115.236.112.0/20,223.252.192.0/19,101.71.154.241/32)->unblockneteasemusic

   domain(geosite:cn)->direct
   ip(geoip:private, geoip:cn)->direct

   ```
   **based on "Proxy Only GFWList"**（基于GFWList模式）：
   ```bash
   outbound: unblockneteasemusic = http(address:"127.0.0.1", port:"18080")

   default: direct

   domain(domain:music.126.net)->direct
   # The next line is for android devices, remove it if you don't use android because it may affects the song-listening record.
   domain(regexp:clientlog\d*.music.163.com)->block
   domain(domain:music.163.com,domain:mam.netease.com,domain:hz.netease.com,full: api.iplay.163.com) && source(172.16.0.0/12)->direct
   domain(domain:music.163.com,domain:mam.netease.com,domain:hz.netease.com,full: api.iplay.163.com)->unblockneteasemusic
   ip(39.105.63.80/32,47.100.127.239/32,118.24.63.156/32,193.112.159.225/32,59.111.128.0/17,115.236.112.0/20,223.252.192.0/19,101.71.154.241/32) && source(172.16.0.0/12)->direct
   ip(39.105.63.80/32,47.100.127.239/32,118.24.63.156/32,193.112.159.225/32,59.111.128.0/17,115.236.112.0/20,223.252.192.0/19,101.71.154.241/32)->unblockneteasemusic

   domain(geosite:geolocation-!cn)->proxy

   ```


5. Set "Transparent Proxy" to "The Same as the Rule Port" ("The Same as PAC Mode" in old version).

6. Enjoy yourself.