# Cloud Anything AWS Demo

一个最小静态 Web 应用，页面只显示：

```text
AWS 部署成功
```

## Docker

```sh
docker build -t cloud-anything-aws-demo .
docker run --rm -p 5200:5200 cloud-anything-aws-demo
```

打开 `http://localhost:5200` 查看页面。
