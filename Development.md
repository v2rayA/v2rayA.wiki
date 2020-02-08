# 开发相关

## 在 docker 环境中开发

```
docker-compose -f docker-compose.dev.yml up --build
```

gin 会监测文件改动并热重载，见[codegangsta/gin](https://github.com/codegangsta/gin)。

如果出现`ERROR: ...Connot start service...container...is not running`，尝试添加参数`-V`

