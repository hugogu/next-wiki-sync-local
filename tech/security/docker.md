---
title: "Docker 使用安全基线"
path: "tech/security/docker"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:14.745Z"
---
# Docker 使用安全基线

> 本文档基于 Docker 官方安全指南、CIS Docker Benchmark 以及生产环境运维实践，系统梳理 Docker 容器化部署的安全配置要求与最佳实践。适用于 DevOps 工程师、安全审计人员及架构师参考。

---

## 1. 主机配置安全

### 1.1 独立存储隔离

Docker 的镜像、容器层、卷数据默认存放在 `/var/lib/docker` 目录下。若该目录与系统根分区共享，当镜像膨胀或日志激增时，可能导致根分区空间耗尽，进而影响宿主机稳定性。

**安全要求：**
- 将 `/var/lib/docker` 挂载到独立的逻辑磁盘或专用分区
- 监控磁盘使用率，设置告警阈值（建议 80%）

**验证命令：**
```shell
grep /var/lib/docker /etc/fstab
# 或检查挂载状态
df -h /var/lib/docker
```

**最佳实践：**
- 使用 LVM 逻辑卷管理，便于动态扩容
- 对 SSD 存储启用 TRIM 支持，延长磁盘寿命
- 考虑使用 `overlay2` 存储驱动时预留 20% 以上的空闲空间

### 1.2 Docker 组成员管控

Docker 守护进程通过 Unix socket（`/var/run/docker.sock`）暴露 API，默认该 socket 的所属组为 `docker`。加入此组的任何用户都能获得与 `root` 等效的权限——可以挂载宿主机任意目录、访问所有容器、甚至在容器内逃逸到宿主机。

**安全要求：**
- 严格审查 `docker` 组成员，仅限运维核心人员
- 定期审计组成员列表
- 禁止将普通开发人员或服务账号加入 `docker` 组

**验证命令：**
```shell
getent group docker
```

**风险示例：**
```shell
# 一个拥有 docker 权限的普通用户即可获取宿主机 root 权限
docker run -v /:/host -it alpine chroot /host
```

### 1.3 内核与系统更新

- 保持宿主机内核版本较新，及时应用安全补丁
- 启用自动安全更新（如 `unattended-upgrades`）
- 禁用不必要的系统服务，缩小攻击面

---

## 2. Docker 守护进程配置

### 2.1 日志级别配置

Docker 守护进程默认日志级别为 `info`，记录关键事件但不过度冗余。生产环境应避免 `debug` 级别，防止敏感信息泄露到日志中。

**安全要求：**
- 确认日志级别为 `info`
- 日志集中采集到安全日志系统（如 ELK、Splunk）
- 日志保留策略符合合规要求

**验证命令：**
```shell
ps -ef | grep dockerd
# 或查看配置文件
cat /etc/docker/daemon.json | grep log-level
```

**推荐配置：**
```json
{
  "log-level": "info",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

### 2.2 TLS 加密通信

默认情况下，Docker 守护进程通过非加密的 Unix socket 本地通信。若启用远程 API（TCP 2375/2376 端口），必须使用 TLS 加密，防止中间人攻击和未授权访问。

**安全要求：**
- 生产环境禁止暴露无认证的 TCP 2375 端口
- 使用 TLS 双向认证（mTLS）保护远程 API
- 证书由内部 CA 签发，定期轮换

**验证命令：**
```shell
ps -ef | grep dockerd
# 确认存在以下参数：
# --tlsverify --tlscacert=/path/to/ca.pem --tlscert=/path/to/server-cert.pem --tlskey=/path/to/server-key.pem
```

**配置示例：**
```shell
dockerd \
  --tlsverify \
  --tlscacert=/etc/docker/ca.pem \
  --tlscert=/etc/docker/server-cert.pem \
  --tlskey=/etc/docker/server-key.pem \
  -H=0.0.0.0:2376
```

### 2.3 Live Restore 机制

当 Docker 守护进程重启或升级时，默认所有容器会被终止。启用 `live-restore` 后，容器可以在守护进程不可用时继续运行，保证业务连续性。

**安全要求：**
- 生产环境启用 `live-restore`
- 注意与 systemd 管理的 Docker 服务兼容性问题

**配置方式：**
```json
{
  "live-restore": true
}
```

**验证命令：**
```shell
docker info --format '{{ .LiveRestoreEnabled }}'
```

### 2.4 禁止临时特权提升

`no-new-privileges` 安全选项防止容器内的进程通过 `setuid`/`setgid` 二进制文件获取额外权限。即使容器以非 root 用户运行，某些程序仍可能通过文件权限位提升权限，此选项可彻底阻断该路径。

**配置方式：**
```json
{
  "no-new-privileges": true
}
```

**验证命令：**
```shell
docker info --format '{{ .SecurityOptions }}'
# 确认包含 no-new-privileges
```

### 2.5 禁用旧版 Registry

Docker v1 Registry 协议存在安全缺陷，已被 v2 取代。禁用旧版协议可防止客户端意外回退到不安全的通信模式。

**配置方式：**
```json
{
  "disable-legacy-registry": true
}
```

### 2.6 禁用 Userland Proxy

Docker 默认使用 userland proxy（`docker-proxy` 进程）处理端口映射。当宿主机内核支持 hairpin NAT（大多数现代内核已支持）时，可直接由 iptables 处理，减少一个潜在的攻击面和性能瓶颈。

**配置方式：**
```json
{
  "userland-proxy": false
}
```

**注意事项：**
- 禁用前确认内核版本 >= 3.6 且启用 hairpin NAT
- 某些旧版网络环境可能依赖 userland proxy

### 2.7 禁止实验性功能

Docker 实验性功能未经充分验证，可能引入安全漏洞或不稳定行为。生产环境必须禁用。

**验证命令：**
```shell
docker version --format '{{ .Server.Experimental }}'
# 应输出 false
```

**配置方式：**
```json
{
  "experimental": false
}
```

---

## 3. 容器镜像与构建安全

### 3.1 使用专用非 root 用户

默认情况下，容器内进程以 `root`（UID 0）运行。一旦容器逃逸，攻击者将直接获得宿主机 root 权限。为每个容器创建专用的非特权用户是最基本的安全隔离手段。

**安全要求：**
- Dockerfile 中显式创建并切换至非 root 用户
- 用户主目录和权限设置最小化
- 避免使用 `USER root` 再切换的复杂逻辑

**正确示例：**
```dockerfile
FROM node:18-alpine

# 创建专用用户组和用户
RUN addgroup -g 1001 -S appgroup && \
    adduser -u 1001 -S appuser -G appgroup

# 设置工作目录并调整所有权
WORKDIR /app
COPY --chown=appuser:appgroup . /app

# 切换到非特权用户
USER appuser

EXPOSE 3000
CMD ["node", "server.js"]
```

**验证命令：**
```shell
docker run --rm your-image id
# 应输出非 0 的 UID，如 uid=1001(appuser)
```

### 3.2 最小化镜像体积

镜像体积越小，攻击面越小。移除构建依赖、缓存和调试工具，只保留运行时必需组件。

**最佳实践：**
- 使用多阶段构建（Multi-stage builds）分离编译和运行环境
- 选择精简基础镜像（`alpine`、`distroless`、`scratch`）
- 清理包管理器缓存和临时文件

**多阶段构建示例：**
```dockerfile
# 构建阶段
FROM golang:1.21 AS builder
WORKDIR /app
COPY . .
RUN go mod download && CGO_ENABLED=0 go build -o /bin/server

# 运行阶段
FROM gcr.io/distroless/static-debian11
COPY --from=builder /bin/server /server
USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/server"]
```

### 3.3 使用 COPY 替代 ADD

`ADD` 指令功能过于强大（支持自动解压和远程 URL 下载），可能引入不可控的外部依赖。`COPY` 仅支持本地文件复制，行为更可预测。

**对比：**

| 特性 | COPY | ADD |
|------|------|-----|
| 本地文件复制 | ✅ | ✅ |
| 远程 URL 下载 | ❌ | ✅（不推荐） |
| 自动解压 tar | ❌ | ✅（不可控） |
| 可预测性 | 高 | 低 |

**推荐做法：**
```dockerfile
# ✅ 推荐
COPY requirements.txt /app/
RUN pip install -r /app/requirements.txt
COPY . /app/

# ❌ 避免
ADD https://example.com/package.tar.gz /app/
ADD package.tar.gz /app/  # 自动解压可能不符合预期
```

### 3.4 镜像安全扫描

- 构建完成后使用 `docker scan` 或 Trivy、Snyk 等工具扫描漏洞
- 建立镜像准入策略，禁止高/严重漏洞镜像进入生产
- 定期重新扫描存量镜像，新漏洞持续监控

---

## 4. 容器运行时安全

### 4.1 AppArmor / SELinux 强制访问控制

Linux 安全模块（LSM）为容器提供额外的强制访问控制层。AppArmor（Ubuntu/Debian 默认）和 SELinux（RHEL/CentOS 默认）可限制容器进程能访问的文件、网络和系统调用。

**安全要求：**
- 生产环境启用 AppArmor 或 SELinux
- 为关键容器定制安全策略配置文件
- 禁止容器加载自定义的宽松策略

**AppArmor 配置示例：**
```shell
# 使用自定义 AppArmor 配置文件启动容器
docker run \
  --security-opt="apparmor:docker-custom-profile" \
  -it centos /bin/bash
```

**验证命令：**
```shell
docker inspect <container_id> --format '{{ .HostConfig.SecurityOpt }}'
```

### 4.2 禁止特权模式

`--privileged` 标志授予容器几乎与宿主机 root 等同的权限：访问所有设备、绕过 cgroup 限制、修改内核参数等。这是容器逃逸的最短路径。

**安全要求：**
- 生产环境绝对禁止 `--privileged`
- 若需特定能力，使用 `--cap-add` 精确授予最小权限
- 定期审计运行中的容器

**验证命令：**
```shell
docker ps --quiet --all | \
  xargs docker inspect --format '{{ .Id }}: Privileged={{ .HostConfig.Privileged }}'
```

**替代方案（按需授权）：**
```shell
# ❌ 危险
docker run --privileged -it ubuntu

# ✅ 精确授权
docker run --cap-add=NET_ADMIN --cap-add=SYS_TIME -it ubuntu
```

### 4.3 禁止挂载主机敏感目录

将宿主机敏感目录（如 `/`、`/etc`、`/var/run/docker.sock`、`/root`）挂载到容器，相当于向容器开放宿主机的核心数据。攻击者一旦进入容器，即可读取或篡改宿主机关键文件。

**高危挂载清单：**

| 宿主机路径 | 风险等级 | 风险说明 |
|-----------|---------|---------|
| `/` | 🔴 极高 | 完整宿主机文件系统暴露 |
| `/etc` | 🔴 极高 | 系统配置、密码哈希泄露 |
| `/var/run/docker.sock` | 🔴 极高 | 获得 docker 组等效权限 |
| `/root` | 🔴 极高 | root 用户全部数据暴露 |
| `/proc` | 🟡 高 | 进程信息、内核参数泄露 |
| `/sys` | 🟡 高 | 内核 sysfs 接口暴露 |

**安全要求：**
- 仅挂载业务必需的最小目录
- 尽量使用 Docker Volume 而非 bind mount
- 必须 bind mount 时，设置为只读（`:ro`）

**安全示例：**
```shell
# ✅ 只读挂载日志目录
docker run -v /var/log/app:/app/logs:ro myapp

# ❌ 危险：暴露整个宿主机
docker run -v /:/host -it alpine
```

### 4.4 禁止容器内运行 SSH 服务

在容器内运行 SSHD 违背了容器"单进程"设计哲学，增加了攻击面。Docker 已提供安全的容器交互机制，无需额外开放 SSH 端口。

**替代方案：**
- 调试容器：`docker exec -it <container_id> /bin/sh`
- 查看日志：`docker logs -f <container_id>`
- 复制文件：`docker cp <container_id>:/path /host/path`

**验证命令：**
```shell
docker exec <instance_id> ps -el
# 确认无 sshd 进程
```

### 4.5 禁止 Host 网络模式

`--network=host` 让容器共享宿主机的网络命名空间，容器可直接监听宿主机所有端口、访问网络接口，且无法通过 Docker 网络策略进行隔离。

**安全要求：**
- 使用 bridge 网络或自定义 overlay 网络
- 仅通过显式端口映射（`-p`）暴露服务
- 敏感服务绑定 `127.0.0.1` 防止外部直接访问

**验证命令：**
```shell
docker ps --quiet --all | \
  xargs docker inspect --format '{{ .Id }}: NetworkMode={{ .HostConfig.NetworkMode }}'
```

### 4.6 限制内存与 CPU 资源

未限制资源的容器可能因内存泄漏或 CPU 密集型任务耗尽宿主机资源，引发拒绝服务（DoS）。

**安全要求：**
- 为每个容器设置内存上限（`--memory`）
- 设置内存交换上限（`--memory-swap`，建议等于 `--memory` 防止 swap 逃逸）
- 设置 CPU 配额（`--cpus`）和份额（`--cpu-shares`）

**配置示例：**
```shell
docker run -m 512m --memory-swap=512m --cpus=1.0 myapp
```

**验证命令：**
```shell
docker ps --quiet --all | \
  xargs docker inspect --format '{{ .Id }}: Memory={{ .HostConfig.Memory }}'
```

### 4.7 根文件系统只读化

将容器根文件系统设为只读（`--read-only`），可防止运行时恶意软件修改系统文件、植入后门。配合 `--tmpfs` 为需要临时写入的目录提供内存文件系统。

**安全要求：**
- 生产环境关键容器启用 `--read-only`
- 将日志、缓存、临时文件目录挂载为 tmpfs
- 持久化数据通过 Volume 挂载到独立路径

**推荐配置：**
```shell
docker run \
  --read-only \
  --tmpfs /run:noexec,nosuid,size=10m \
  --tmpfs /tmp:noexec,nosuid,size=50m \
  -v app-data:/data \
  centos /bin/bash
```

**验证命令：**
```shell
docker ps --quiet --all | \
  xargs docker inspect --format '{{ .Id }}: ReadonlyRootfs={{ .HostConfig.ReadonlyRootfs }}'
```

### 4.8 入口网络流量限定

默认情况下，容器端口映射（`-p 8080:80`）会监听宿主机所有接口（`0.0.0.0`）。若宿主机有多个网卡（公网 + 内网），可能意外将服务暴露到公网。

**安全要求：**
- 显式绑定端口到特定 IP 地址
- 内网服务仅绑定内网接口
- 公网服务前置反向代理或负载均衡

**配置示例：**
```shell
# 仅监听内网接口
docker run -p 192.168.1.10:8080:80 myapp

# 仅监听本地（用于本地开发或 sidecar 模式）
docker run -p 127.0.0.1:8080:80 myapp
```

**验证命令：**
```shell
docker ps --quiet | \
  xargs docker inspect --format '{{ .Id }}: Ports={{ .NetworkSettings.Ports }}'
```

### 4.9 禁止共享 PID 命名空间

`--pid=host` 让容器与宿主机共享进程命名空间，容器内可以查看和信号控制宿主机所有进程，严重破坏隔离性。

**安全要求：**
- 禁止 `--pid=host`，使用独立的 PID 命名空间
- 仅在极少数监控场景（如 node-exporter）使用，且需严格审批

**验证命令：**
```shell
docker ps --quiet --all | \
  xargs docker inspect --format '{{ .Id }}: PidMode={{ .HostConfig.PidMode }}'
```

### 4.10 禁止 docker exec 附加用户参数

使用 `docker exec --user` 以非容器默认用户执行命令，可能绕过 Dockerfile 中设置的安全上下文，导致权限提升或审计追踪困难。

**安全要求：**
- `docker exec` 不附加 `--user` 参数
- 调试时使用容器预设的用户身份
- 如需切换用户，在容器内使用 `su` 或 `sudo`（需预先配置）

### 4.11 容器重启策略

设置合理的重启策略，防止故障容器无限重启消耗资源，同时保证临时故障自动恢复。

**推荐配置：**
```shell
# 失败时最多重试 5 次，之后保持停止状态等待人工介入
docker run --detach --restart=on-failure:5 nginx
```

**策略对比：**

| 策略 | 行为 | 适用场景 |
|------|------|---------|
| `no` | 不自动重启 | 一次性任务、批处理 |
| `on-failure` | 退出码非 0 时重启 | 大多数服务 |
| `on-failure:5` | 失败最多重启 5 次 | 生产环境推荐 |
| `always` | 总是重启 | 守护进程、关键服务 |
| `unless-stopped` | 除非手动停止，否则总是重启 | 开发环境 |

---

## 5. 安全审计与持续监控

### 5.1 定期基线核查

建立自动化脚本，定期对照本基线检查 Docker 配置和运行容器状态：

```shell
#!/bin/bash
# docker-security-audit.sh

echo "=== Docker 安全基线核查 ==="

# 1. 检查特权容器
echo "[1] 特权容器检查:"
docker ps --quiet --all | \
  xargs docker inspect --format '{{ .Id }}: Privileged={{ .HostConfig.Privileged }}' | \
  grep "Privileged=true"

# 2. 检查 host 网络模式
echo "[2] Host 网络模式检查:"
docker ps --quiet --all | \
  xargs docker inspect --format '{{ .Id }}: NetworkMode={{ .HostConfig.NetworkMode }}' | \
  grep "NetworkMode=host"

# 3. 检查 root 用户运行
echo "[3] Root 用户运行检查:"
docker ps --quiet --all | \
  xargs docker inspect --format '{{ .Id }}: User={{ .Config.User }}' | \
  grep "User=$\|User=0:\|User=root"

# 4. 检查敏感目录挂载
echo "[4] 敏感目录挂载检查:"
docker ps --quiet --all | \
  xargs docker inspect --format '{{ .Id }}: Binds={{ .HostConfig.Binds }}' | \
  grep -E "(/:/|/etc:/|/root:/|/var/run/docker.sock)"

echo "=== 核查完成 ==="
```

### 5.2 镜像漏洞扫描流水线

将镜像扫描集成到 CI/CD 流程：

```yaml
# .gitlab-ci.yml 示例
stages:
  - build
  - scan
  - deploy

build_image:
  stage: build
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .

scan_image:
  stage: scan
  script:
    - trivy image --severity HIGH,CRITICAL --exit-code 1 $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
  allow_failure: false

deploy:
  stage: deploy
  script:
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
```

### 5.3 运行时行为监控

- 使用 Falco 检测容器异常行为（如意外特权提升、敏感文件访问）
- 监控容器资源使用，及时发现资源耗尽攻击
- 记录所有 `docker exec` 操作到审计日志

---

## 6. 总结速查表

| 安全域 | 关键措施 | 验证命令 |
|--------|---------|---------|
| 主机配置 | `/var/lib/docker` 独立磁盘 | `df -h /var/lib/docker` |
| 主机配置 | `docker` 组成员管控 | `getent group docker` |
| 守护进程 | 日志级别 `info` | `docker info \| grep 'Logging Driver'` |
| 守护进程 | TLS 远程 API | `ps -ef \| grep tlsverify` |
| 守护进程 | Live Restore 启用 | `docker info \| grep 'Live Restore'` |
| 守护进程 | 禁用实验性功能 | `docker version --format '{{ .Server.Experimental }}'` |
| 镜像构建 | 非 root 用户运行 | `docker run --rm image id` |
| 镜像构建 | 使用 COPY 替代 ADD | 检查 Dockerfile |
| 镜像构建 | 多阶段构建最小化 | 检查 Dockerfile |
| 运行时 | 禁止特权模式 | `docker inspect \| grep Privileged` |
| 运行时 | 禁止敏感目录挂载 | `docker inspect \| grep Binds` |
| 运行时 | 禁止容器内 SSH | `docker exec ps -el` |
| 运行时 | 禁止 host 网络 | `docker inspect \| grep NetworkMode` |
| 运行时 | 限制内存/CPU | `docker inspect \| grep Memory` |
| 运行时 | 根文件系统只读 | `docker inspect \| grep ReadonlyRootfs` |
| 运行时 | 端口绑定限定 IP | `docker inspect \| grep Ports` |
| 运行时 | 禁止共享 PID | `docker inspect \| grep PidMode` |
| 运行时 | 合理重启策略 | `docker inspect \| grep RestartPolicy` |

---

## 参考资源

- [Docker 官方安全文档](https://docs.docker.com/engine/security/)
- [CIS Docker Benchmark v1.6.0](https://www.cisecurity.org/benchmark/docker)
- [NIST SP 800-190: Application Container Security Guide](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-190.pdf)
- [OWASP Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)
- [Linux Kernel Capabilities 文档](https://man7.org/linux/man-pages/man7/capabilities.7.html)

