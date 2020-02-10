## RoutingA路由语言(under development)

V2RayA可使用RoutingA语言书写路由，这是一种简易实现的v2ray路由书写语言，它将被编译为v2ray-core所支持的json格式。

### example

```rust
# 自定义outbound
outbound: http(address: 127.0.0.1, port: 8080, user: 'my-username', pass: 'my-password', tag: httpout)
outbound: socks(address: 127.0.0.1, port: 10800, user: "my-username", pass: "my-password", tag: socksout)

# 设置默认outbound
default: httpout

# 默认情况下有proxy、block、direct三个outbound tag

# 普通的路由规则书写方式
domain(domain: v2raya.mzz.pub) -> socksout
domain(full: dns.google) -> proxy
domain(contains: .google.) -> proxy
ip(127.0.0.1) -> direct
ip(192.168.0.0/16) -> direct
extern(ip, geoip, private) -> direct
extern(domain, geosite, category-ads) -> block

# and规则
ip(8.8.8.8) and network(tcp, udp) and port(1-1023, 8443) -> proxy
ip(1.1.1.1) and protocol(http) -> direct
```

+ 双引号或单引号可省可不省，如出现特殊字符如逗号则无法省略。

+ 最先书写的路由规则将优先被匹配。

