好的，Yuntao。我们把这整个过程按照逻辑顺序，从头到尾整理成一份清晰、严谨、可直接放入项目 README 的操作手册。这不仅是给你自己看，也是给任何需要复现这个环境的合作者看的。

---

## 项目简介

本项目用于学习如何使用等变图神经网络（EGNN）预测共享单车的需求量。环境基于 Docker，使用 NVIDIA GPU 进行训练，基础镜像为 `nvcr.io/nvidia/pytorch:24.01-py3`。

---

## 环境初始化完整步骤

以下步骤假定服务器已安装 NVIDIA 驱动和 Docker（版本 20.10+），且操作系统为 Ubuntu / Debian x86_64。

### 0. 前置检查

```bash
nvidia-smi                 # 确保 GPU 驱动已安装且可用
docker version             # 确保 Docker Engine 正常工作
```

### 1. 配置 Docker 镜像加速（可选，国内服务器推荐）

使用清华大学镜像源加速 Docker Hub 拉取速度：

```bash
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<-'EOF'
{
    "registry-mirrors": ["https://docker.mirrors.tuna.tsinghua.edu.cn"]
}
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
```

> **注意**：如果清华镜像站 DNS 解析失败（如 `no such host`），可暂时移除该配置或换用中科大镜像 `https://docker.mirrors.ustc.edu.cn`。

### 2. 清理旧构建缓存（避免残留干扰）

```bash
docker builder prune -f
```

如果之前有运行的旧容器，也建议清理：
```bash
docker compose down   # 仅当存在旧服务时才需要
```

### 3. 修改 `docker-compose.yml`（若存在 `version` 字段）

较新版的 Docker Compose 已废弃 `version` 属性。如果你的 `docker-compose.yml` 顶部有类似 `version: '3.x'` 的行，请直接删除。同时修正环境变量中的拼写（`NVIDIA_VISIBLE_DEVICE` → `NVIDIA_VISIBLE_DEVICES`）：

```yaml
services:
  bike-egnn:
    build: .
    image: bike-egnn:latest
    container_name: bike-egnn
    volumes:
      - .:/workspace
    working_dir: /workspace
    environment:
      - NVIDIA_VISIBLE_DEVICES=all     # 注意是 DEVICES，复数
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    stdin_open: true
    tty: true
```

### 4. 构建项目镜像

使用无缓存构建，并通过环境变量绕过可能的元数据写入错误：

```bash
COMPOSE_BAKE=false docker compose build --no-cache
```

构建成功后，本地会出现 `bike-egnn:latest` 镜像。

### 5. 安装 NVIDIA Container Toolkit（若未安装）

当你无法访问 NVIDIA 官方 apt 仓库（例如 `nvidia.github.io` 连接被重置）时，可从 GitHub 手动下载安装：

```bash
# 使用代理加速下载（视网络情况可选）
wget https://ghproxy.com/https://github.com/NVIDIA/nvidia-container-toolkit/releases/download/v1.20.0-rc.1/nvidia-container-toolkit_1.20.0-rc.1_deb_amd64.tar.gz

# 解压
tar -xzf nvidia-container-toolkit_1.20.0-rc.1_deb_amd64.tar.gz
cd release-v1.20.0-rc.1-experimental/packages/ubuntu18.04/amd64

# 安装所有 deb 包并自动修复依赖
sudo dpkg -i *.deb
sudo apt-get install -f -y
```

### 6. 配置 Docker 运行时以使用 GPU

执行以下命令，自动将 `nvidia` 运行时写入 Docker 配置：

```bash
sudo nvidia-ctk runtime configure --runtime=docker
```

手动检查 `/etc/docker/daemon.json`，确保包含以下内容（注意与镜像加速器合并）：

```json
{
    "registry-mirrors": ["https://docker.mirrors.tuna.tsinghua.edu.cn"],
    "runtimes": {
        "nvidia": {
            "path": "nvidia-container-runtime",
            "args": []
        }
    }
}
```

重启 Docker 使配置生效：

```bash
sudo systemctl restart docker
```

### 7. 验证 GPU 是否对容器可用

直接使用项目镜像测试（无需拉取额外镜像）：

```bash
docker run --rm --gpus all bike-egnn:latest nvidia-smi
```

如果输出包含 GPU 型号、驱动版本和 CUDA 版本的表格，则配置成功。

### 8. 启动开发容器

以后台模式启动服务：

```bash
docker compose up -d
```

查看容器状态：

```bash
docker compose ps
```

进入容器进行交互式操作（所有代码位于 `/workspace`）：

```bash
docker exec -it bike-egnn bash
```

### 9. 停止与清理

完成实验后，可停止并移除容器和网络（镜像保留）：

```bash
docker compose down
```

---

## 常见问题速查

| 现象 | 可能原因 | 解决方式 |
|------|----------|----------|
| `could not select device driver "nvidia"` | 未安装或未配置 nvidia-container-toolkit | 按第5-6步重新安装配置 |
| `version is obsolete` 警告 | docker-compose.yml 含过时的 `version` 字段 | 直接删除该行 |
| 清华镜像站 DNS 解析失败 | 网络限制 | 临时移除 `registry-mirrors` 或更换为 USTC 镜像 |
| 构建时 `no such file or directory` 错误 | Compose 版本冲突 | 使用 `docker compose`（非 `docker-compose`），并加上 `COMPOSE_BAKE=false` |

---

Yuntao，这份文档现在可以直接追加到你的 `README.md` 中。它覆盖了从零开始到成功运行容器的全部关键节点，并且对可能出现的网络问题给出了替代路径。未来在任何一台新服务器上，只要按这个顺序执行，你的 EGNN 实验环境就能快速重现。