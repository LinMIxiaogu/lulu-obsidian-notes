# 微调模型的 Docker 部署流程

对于微调后的 BERT、多模态模型、生图模型等，企业中常见的方式是将模型推理服务封装成 Docker 镜像，再在 GPU 云服务器上启动容器。

```text
GPU 云服务器
    │
    │  Docker 启动容器
    ▼
Docker Container
    │
    │  CMD / ENTRYPOINT 自动启动模型服务
    ▼
FastAPI / Flask 推理服务
    │
    │  加载微调后的模型权重
    ▼
GPU 推理
```

## 1. 宿主服务器准备

服务器端需要：

- Linux
- NVIDIA Driver
- Docker
- `nvidia-container-toolkit`

> 在大多数 GPU 云服务器平台上，创建实例时可以选择自动安装 NVIDIA 驱动，或直接选择预装 GPU 驱动的深度学习镜像。Docker 和 `nvidia-container-toolkit` 是否预装取决于具体镜像，部署前检查即可。

可以使用以下命令检查：

```bash
nvidia-smi
docker --version
nvidia-ctk --version
```

## 2. Dockerfile：安装依赖并设置服务自动启动

`Dockerfile` 通常负责：

- 准备 Python 环境
- 安装 PyTorch、Transformers、Diffusers 等项目依赖
- 复制模型服务代码
- 指定容器启动后自动运行 `server.py`

```dockerfile
FROM pytorch/pytorch:2.6.0-cuda12.4-cudnn9-runtime

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY server.py .
COPY model/ ./model/

EXPOSE 8000

CMD ["python", "server.py"]
```

`CMD ["python", "server.py"]` 表示：

> Docker 容器一启动，就会自动启动模型服务，不需要再手动进入容器执行 `python server.py`。

## 3. 方式一：使用 docker 直接启动

先构建镜像：

```bash
docker build -t your-model-service .
```

再启动容器：

```bash
docker run -d \
  --name model-service \
  --gpus all \
  -p 8000:8000 \
  --restart unless-stopped \
  your-model-service
```

由于 `Dockerfile` 中已经配置了 `CMD`，因此这条 `docker run` 命令会同时完成：

```text
启动 Docker 容器
    ↓
自动执行 python server.py
    ↓
加载模型权重
    ↓
对外提供 8000 端口的推理服务
```

## 4. 方式二：使用 compose.yaml 一键启动

`compose.yaml` 通常负责：

- 调用 `Dockerfile` 构建镜像
- 配置 GPU
- 配置端口映射
- 挂载模型目录
- 配置环境变量和重启策略
- 用一条命令完成镜像构建和容器启动

```yaml
services:
  model-service:
    build: .
    container_name: model-service
    ports:
      - "8000:8000"
    gpus: all
    restart: unless-stopped
    volumes:
      - ./model:/app/model:ro
    environment:
      MODEL_PATH: /app/model
```

执行：

```bash
docker compose up -d --build
```

这一条命令会完成：

```text
读取 Dockerfile
    ↓
安装镜像内的 Python、PyTorch 和项目依赖
    ↓
构建镜像
    ↓
创建并启动容器
    ↓
通过 CMD 自动启动 server.py
    ↓
加载模型并对外提供推理服务
```

`Dockerfile + compose.yaml` 是单机或少量 GPU 服务器上很常见的企业级部署方式。

## 5. 方式三：先启动容器，再手动启动服务

也可以先启动一个容器并进入 Shell：

```bash
docker run -it \
  --name model-service \
  --gpus all \
  -p 8000:8000 \
  your-model-image \
  bash
```

然后在容器内手动执行：

```bash
python server.py
```

或者对已在后台运行的容器执行：

```bash
docker exec -it model-service python server.py
```

这种方式能够直观看到容器内的执行过程，适合本地开发、调试和排查问题。正式部署中通常使用 `CMD` 或 `ENTRYPOINT` 让服务随容器自动启动，以便 Docker 正确监控进程、重启服务和收集日志。

## 6. 模型服务的请求链路

```text
HTTP 请求
    │
    ▼
FastAPI / Flask 接口
    │
    ▼
已加载的微调模型
    │
    ▼
GPU 计算
    │
    ▼
返回推理结果
```

## 7. 更大规模的企业部署

当模型服务需要多机、弹性扩容、滚动发布或故障自愈时，企业会进一步使用 Kubernetes：

```text
Docker 镜像
    ↓
Kubernetes Deployment
    ↓
Pod 启动
    ↓
容器通过 CMD / ENTRYPOINT 自动启动模型服务
```

无论使用 `docker run`、`docker compose` 还是 Kubernetes，本质都是：

> 容器负责封装运行环境，模型服务负责加载微调权重、调用 GPU 并对外提供推理接口。
