# Go Module Proxy

使用 **[goproxy/goproxy](https://github.com/goproxy/goproxy)**（`ghcr.io/goproxy/goproxy`），持续维护，**完整支持模块 proxy + sumdb**。

本目录通过**挂载本地编译二进制**部署，便于使用自定义访问日志等改动。

## 两个 “goproxy” 别混

| | Docker Hub `goproxy/goproxy` | `ghcr.io/goproxy/goproxy`（本目录） |
|---|---|---|
| 仓库 | [goproxyio/goproxy](https://github.com/goproxyio/goproxy) | [goproxy/goproxy](https://github.com/goproxy/goproxy) |
| 最后更新 | ~2024，镜像偏旧 | 2026 仍在更新 |
| CLI | `-listen -proxy -cacheDir` | `server --address --cacher-dir --proxied-sumdbs` |
| sumdb | 简陋代理，仅少数 DB，易在内网失败 | `--proxied-sumdbs` 可指定 goproxy.cn 等上游 |
| 访问日志 | `goproxy.io:` 风格 | 支持 `--access-log-prefix`（默认 `goproxy:`） |

Docker Hub 版 sumdb 能力弱、镜像久未更新，**不推荐**继续用。

## 构建与启动

在项目根目录编译 Linux 二进制（需与容器架构一致，如 amd64）：

```bash
CGO_ENABLED=0 go build -trimpath -ldflags "-s -w" -o release/bin/goproxy ./cmd/goproxy
```

启动：

```bash
cd release
cp .env.example .env
docker compose up -d
docker compose logs -f
```

`docker-compose.yaml` 将 `./bin/goproxy` 挂载到容器内 `/usr/local/bin/goproxy`，覆盖镜像自带二进制；运行时依赖（git 等）仍来自官方镜像。

## 访问日志

启用后输出 goproxyio 风格日志，例如：

```text
goproxy: ------ --- /github.com/foo/bar/@v/v1.0.0.zip [cached]
goproxy: 0.013s 200 /github.com/foo/bar/@v/v1.0.0.zip
```

- 缓存命中：`------ --- {path} [cached]`
- 非缓存：`{duration}s {status} {path}`
- 默认跳过 `/healthz`

可通过环境变量或命令行调整前缀：

```bash
# .env
ACCESS_LOG_PREFIX=goproxy.io:
```

## 能力说明

- **模块**：`GOPROXY=https://goproxy.cn,direct` 作上游，本地 `--cacher-dir=/cache` 缓存
- **sumdb**：同端口 `http://<host>:8081/sumdb/sum.golang.org/...`，上游走 goproxy.cn

## 健康检查

```bash
curl -i http://127.0.0.1:8081/healthz
curl -i http://127.0.0.1:8081/sumdb/sum.golang.org/supported
```

## 客户端

`GOPROXY` 只负责模块下载；`GOSUMDB=sum.golang.org` 会**直连**官方校验库，不会走本 proxy。内网或需统一审计时，应显式指定 sumdb 代理 URL：

```bash
# 模块走 proxy
go env -w GOPROXY=http://10.18.1.20:8081,direct

# sumdb 也走 proxy（格式：<名称> <URL>，中间有空格，建议加引号）
go env -w GOSUMDB="sum.golang.org http://10.18.1.20:8081/sumdb/sum.golang.org"

go clean -modcache
go mod download -x github.com/gin-gonic/gin@v1.9.1
```

`-x` 输出中应同时出现：

```text
# get http://10.18.1.20:8081/github.com/gin-gonic/gin/@v/v1.9.1.zip
# get http://10.18.1.20:8081/sumdb/sum.golang.org/lookup/github.com/gin-gonic/gin@v1.9.1
```

私有模块不走 sumdb 校验时，按需设置 `GONOSUMDB` / `GOPRIVATE`（与 proxy 配置无关）。

## 环境变量

| 变量 | 默认 |
|------|------|
| `GOPROXY_PORT` | `8081` |
| `UPSTREAM_GOPROXY` | `https://goproxy.cn,direct` |
| `SUMDB_PROXY` | `sum.golang.org https://goproxy.cn/sumdb/sum.golang.org` |
| `GOPROXY_IMAGE` | `ghcr.io/goproxy/goproxy:latest` |
| `ACCESS_LOG_PREFIX` | `goproxy:` |
