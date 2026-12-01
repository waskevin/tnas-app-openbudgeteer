# OpenBudgeteer for TerraMaster TOS

OpenBudgeteer  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

OpenBudgeteer 是个人预算、账户和支出跟踪应用，可在自有 NAS 上运行并通过 Web 界面管理家庭财务记录。

本编排按上游配置拆分为应用、MariaDB 和 Redis 三个服务：Web 端口映射为 NAS `10082`，数据库持久化到 `openbudgeteer_db:/var/lib/mysql`，Redis 持久化到 `openbudgeteer_redis:/data`。安装时必须在 TOS 应用设置中提供 `OPENBUDGETEER_DB_PASSWORD` 和 `OPENBUDGETEER_ROOT_PASSWORD`，不使用仓库内置默认密码。

- 上游项目：https://github.com/TheAxelander/OpenBudgeteer
- Docker 镜像：axelander/openbudgeteer:pre-release
- 项目仓库：https://github.com/waskevin/tnas-app-openbudgeteer

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 pre-release，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker run -d --name openbudgeteer --restart unless-stopped -e TZ=Asia/Shanghai axelander/openbudgeteer:pre-release
```

如应用提供 Web UI，请根据上游文档和镜像暴露端口配置 TOS 应用端口映射；不要直接复用系统保留端口。数据目录应映射到 NAS 应用数据目录，以便升级和备份。

## 配置与数据

- 配置项以官方镜像文档为准。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 OpenBudgeteer 上游项目许可证为准。

## 相关链接

- 上游：https://github.com/TheAxelander/OpenBudgeteer
- 镜像：https://hub.docker.com/r/axelander/openbudgeteer

## 仓库文件

- README.md：项目说明与双架构部署说明。
- app-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
