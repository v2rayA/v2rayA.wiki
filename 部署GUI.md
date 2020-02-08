# 部署GUI

一般情况下可使用[demo](https://v2raya.mzz.pub/)即可满足需求，如有部署GUI的必要，可参考下述文档：

**使用docker一键部署**

```
docker pull mzz2017/v2raya-gui
docker run --name v2raya-gui -d -p <port>:80 mzz2017/v2raya-gui
```

将上述`<port>`替换为任一本地端口即可。

**手动部署**

见 [README](https://github.com/mzz2017/V2RayA/tree/master/gui#v2raya-gui)

