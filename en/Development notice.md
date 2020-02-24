## Develop in docker

```
docker-compose -f docker-compose.dev.yml up --build
```

gin will watch files and reload automatically, see [codegangsta/gin](https://github.com/codegangsta/gin)。

If prompted `ERROR: ...Connot start service...container...is not running`, try adding argument`-V`

