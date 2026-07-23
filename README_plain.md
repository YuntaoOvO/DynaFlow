This is a project to learn how to build a EGNN to predict the shared-bike demand.
```bash
# 清华源（可选）
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<-'EOF'
{
 "registry-mirrors": ["https://docker.mirrors.tuna.tsinghua.edu.cn"]
}
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
```

```bash
docker builder prune -f
COMPOSE_BAKE=false docker compose build --no-cache

# 如果之前有旧容器运行，先清理（可选）
docker compose down

wget https://ghproxy.com/https://github.com/NVIDIA/nvidia-container-toolkit/releases/download/v1.20.0-rc.1/nvidia-container-toolkit_1.20.0-rc.1_deb_amd64.tar.gz
tar -xzf nvidia-container-toolkit_1.20.0-rc.1_deb_amd64.tar.gz
cd release-v1.20.0-rc.1-experimental/packages/ubuntu18.04/amd64
sudo dpkg -i *.deb
```
检查 /etc/docker/daemon.json，确保包含：

```json
{
  "runtimes": {
    "nvidia": {
      "path": "nvidia-container-runtime",
      "args": []
    }
  }
}
```
验证 GPU 容器访问
使用项目本地镜像：

```bash
docker run --rm --gpus all bike-egnn:latest nvidia-smi
```

```bash
# 启动服务（后台运行）
docker compose up -d

# 进入容器
docker exec -it bike-egnn bash

```