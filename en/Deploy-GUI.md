Generally, [demo](https://v2raya.mzz.pub/) can meet your needs. If you want to deploy GUI yourself, you can refer to the following documents:

## One-click deployment with docker

```
docker run --name v2raya-gui -d --restart=always -p <port>:80 mzz2017/v2raya-gui
```

Replace above `<port>` with any local port.

## Deploy manually

If you want to deploy the GUI in this case where docker is not available, you can use nginx, apache and other web servers to map the following static files:

**Use compiled static pages**

[https://github.com/mzz2017/v2raya-web](https://github.com/mzz2017/v2raya-web)

**Or compile it yourself**

See [README](https://github.com/mzz2017/V2RayA/tree/master/gui)

