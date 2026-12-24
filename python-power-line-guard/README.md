# Python 运行镜像

在 teacherpan/docker 仓库的 python-power-line-guard-1.0.0 分支根目录执行一次，构建平台应与部署机一致。

```sh
docker build -t python-power-line-guard:1.0.0 ./python-power-line-guard
```

若在其他机器构建，将镜像打上包含仓库地址的标签并推送。将 GitLab 变量 `POWER_LINE_GUARD_PYTHON_IMAGE` 设为相同的完整镜像名。以下示例中的仓库地址需替换为实际地址。

```sh
image=registry.example.com/team/python-power-line-guard:1.0.0
docker tag python-power-line-guard:1.0.0 "$image"
docker push "$image"
```

自动构建时将上下文设为 `python-power-line-guard`，使用其中的 Dockerfile。默认基础镜像为 `python:3.12-slim`，内网构建可添加 `--build-arg PYTHON_BASE=mirror.yunzhi.local:5000/library/python:3.12-slim`。可通过 `docker build --build-arg` 设置 `PIP_INDEX_URL`、`PIP_TIMEOUT` 和 `PIP_RETRIES`，默认超时 120 秒、重试 5 次。构建时执行 pip 依赖检查和模块导入测试。

本目录的 requirements.txt 汇总三个服务的 Linux 依赖。服务依赖变化时同步更新此文件，构建新版本并更新部署变量。仅修改业务代码、台账或权重时，直接发布项目 tag 即可。启动命令和挂载目录见 power-line-guard 仓库的 `cd/docker-compose.yml`。
