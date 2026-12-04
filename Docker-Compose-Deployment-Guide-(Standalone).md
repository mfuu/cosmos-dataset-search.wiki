# 单机部署指南

面向没有 NVIDIA AI Enterprise 订阅、无法访问 NGC / 公网镜像仓库的环境，用本仓库源码在单机上从零部署 Cosmos Dataset Search（CDS）+ React Web UI。

> 适用版本：本仓库 `deploy` 分支（基于 v1.2.0 API，新增离线部署脚本与 React Web UI）

## 目录

- [硬件要求](#硬件要求)
- [路径约定](#路径约定)
- [阶段 A：服务器基础](#阶段-a服务器基础)
- [阶段 B：代码与配置](#阶段-b代码与配置)
- [阶段 C：模型](#阶段-c模型)
- [阶段 D：构建镜像](#阶段-d构建镜像)
- [阶段 E：Compose overlay](#阶段-ecompose-overlay)
- [阶段 F：启动与验收](#阶段-f启动与验收)
- [阶段 G：初始化集合与导入视频](#阶段-g初始化集合与导入视频)
- [阶段 H：使用 Web UI](#阶段-h使用-web-ui)
- [日常运维](#日常运维)
- [故障排查](#故障排查)
- [相关文档](#相关文档)

## 硬件要求

| 项   | 最低                                   | 推荐                            |
| ---- | -------------------------------------- | ------------------------------- |
| CPU  | 8 核                                   | 16 核                           |
| 内存 | 32 GB                                  | 64 GB                           |
| GPU  | NVIDIA Ampere+，16 GB 显存，支持 NVDEC | L4 / L40S / A100 / H100，24 GB+ |
| 磁盘 | 100 GB 可用                            | 200 GB+ SSD                     |

视频解码走 NVDEC 硬解，没有 CPU 回退，没有 NVIDIA GPU 无法运行。

## 路径约定

下文用 `$CDS_ROOT` 表示部署根目录，默认 `$HOME/cds`。每条新终端会话先执行：

```bash
export CDS_ROOT="$HOME/cds"
```

## 阶段 A：服务器准备

### 1. 系统包与 Docker

```bash
sudo apt update
sudo apt install -y curl git git-lfs ffmpeg python3.10 python3.10-venv build-essential

curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
```

### 2. NVIDIA Container Toolkit

已安装可跳过

```bash
sudo apt-get update && sudo apt-get install -y --no-install-recommends ca-certificates curl gnupg2

curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey \
  | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg \
  && curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list \
  | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' \
  | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

sudo apt-get update
export NVIDIA_CONTAINER_TOOLKIT_VERSION=1.20.0-1
sudo apt-get install -y \
    nvidia-container-toolkit=${NVIDIA_CONTAINER_TOOLKIT_VERSION} \
    nvidia-container-toolkit-base=${NVIDIA_CONTAINER_TOOLKIT_VERSION} \
    libnvidia-container-tools=${NVIDIA_CONTAINER_TOOLKIT_VERSION} \
    libnvidia-container1=${NVIDIA_CONTAINER_TOOLKIT_VERSION}

sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

### 3. UV

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source "$HOME/.local/bin/env"
uv --version
```

### 4. 目录与 hosts 解析

```bash
mkdir -p "$CDS_ROOT"/{data,models,source}

# 让宿主机能解析 Compose 网络内的容器名（主机侧脚本用得到）
grep -q ' localstack' /etc/hosts || \
  echo '127.0.0.1 localstack milvus cosmos-embed visual-search' | sudo tee -a /etc/hosts
```

### 5. 代理环境（如适用）

```bash
echo 'export NO_PROXY=localhost,127.0.0.1,localstack,milvus,cosmos-embed,visual-search' >> ~/.bashrc
echo 'export no_proxy=$NO_PROXY' >> ~/.bashrc
source ~/.bashrc
```

### 6. 阶段验收

```bash
docker --version
docker compose version
nvidia-smi
uv --version
```

## 阶段 B：代码与配置

### 1. 获取代码

```bash
git clone https://github.com/mfuu/cosmos-dataset-search.git \
  "$CDS_ROOT/source/cosmos-dataset-search"

cd "$CDS_ROOT/source/cosmos-dataset-search"

git switch -c deploy --track origin/deploy
```

### 2. 安装 Python 环境与 CDS CLI

```bash
cd "$CDS_ROOT/source/cosmos-dataset-search"

# 国内服务器可切镜像站
export UV_INDEX_URL=https://mirrors.aliyun.com/pypi/simple
export UV_DEFAULT_INDEX=https://mirrors.aliyun.com/pypi/simple

make install PYTHON=python3.10
source .venv/bin/activate
cds --help
```

### 3. 配置 .env

```bash
cd "$CDS_ROOT/source/cosmos-dataset-search/deploy/standalone"
cp .env.example .env
```

按 `$CDS_ROOT` 的实际值核对以下项（示例以 `/home/cosmos/cds` 为例）：

```ini
DATA_DIR=/home/cosmos/cds/data

COSMOS_EMBED_IMAGE=cvds-cosmos-embed-oss-pytorch:local
VISUAL_SEARCH_IMAGE=visual-search:local

COSMOS_EMBED_MODEL_HOST_PATH=/home/cosmos/cds/models/cosmos-embed1
```

### 4. 去掉 NGC 订阅限制

`validate-env` 服务仍会强制要求 `NVIDIA_API_KEY` 和 `docker login nvcr.io`。没有订阅时生成无 NGC 校验的副本，并让 Compose 使用它：

```bash
cd "$CDS_ROOT/source/cosmos-dataset-search"

cp deploy/standalone/scripts/validate_env.sh \
  deploy/standalone/scripts/validate_env.no-ngc.sh

python3 - <<'PY'
from pathlib import Path
p = Path("deploy/standalone/scripts/validate_env.no-ngc.sh")
s = p.read_text()
chunks = [
    "check_required NVIDIA_API_KEY\n",
    'check_not_placeholder NVIDIA_API_KEY "<your_api_key>"\n'
    'log_info "NVIDIA_API_KEY detected: $(mask_secret "$NVIDIA_API_KEY")"\n',
    'check_docker_login "nvcr.io"\n',
]
for chunk in chunks:
    if chunk not in s:
        raise SystemExit(f"expected line not found: {chunk!r}")
    s = s.replace(chunk, "")
p.write_text(s)

p = Path("deploy/standalone/docker-compose.build.yml")
s = p.read_text()
old = 'command: ["/workspace/scripts/validate_env.sh"]'
new = 'command: ["/workspace/scripts/validate_env.no-ngc.sh"]'
if old not in s:
    raise SystemExit("validate-env command not found")
p.write_text(s.replace(old, new))
PY

chmod +x deploy/standalone/scripts/validate_env.no-ngc.sh
```

## 阶段 C：模型

### 1. 下载模型

```bash
cd "$CDS_ROOT/source/cosmos-dataset-search"
make download-ce1-model
```

模型下载到 `COSMOS_EMBED_MODEL_HOST_PATH`，脚本会自动 `chmod -R a+rX`。

#### 若服务器下载慢，可以本地下载后上传

本地：

```bash
uv tool install huggingface_hub

export HF_ENDPOINT=https://hf-mirror.com     # 直连不通时用镜像
hf download nvidia/Cosmos-Embed1-224p \
  --revision 787e0b996f5260a71ad474a283c90539a2e12986 \
  --local-dir ~/cosmos-embed1

# tar -h 解引用符号链接，否则服务器上链接会断
cd ~ && tar -hczf cosmos-embed1.tgz cosmos-embed1
scp ~/cosmos-embed1.tgz <user>@<server>:$CDS_ROOT/
```

服务器：

```bash
tar xzf "$CDS_ROOT/cosmos-embed1.tgz" -C "$CDS_ROOT/models"
chmod -R a+rX "$CDS_ROOT/models/cosmos-embed1"
```

### 3. 验收

```bash
cd "$CDS_ROOT/source/cosmos-dataset-search"
source .venv/bin/activate
python3 -m src.cosmos_embed_oss.model_integrity "$CDS_ROOT/models/cosmos-embed1"
# 输出 Verified nvidia/Cosmos-Embed1-224p@787e0b...
```

## 阶段 D：构建镜像

### 1. 基础镜像

```bash
cd "$CDS_ROOT/source/cosmos-dataset-search"
make download-ce1-model
make build-python-base build-cosmos-embed-oss-pytorch build-visual-search
```

这会构建 `python-base:local`、`cvds-cosmos-embed-oss-pytorch:local`、`visual-search:local`。

### 2. React Web UI 镜像（可选）

```bash
cd "$CDS_ROOT/source/cosmos-dataset-search"
make build-visual-search-ui
```

#### 若服务器无法拉取 Node.js 20+ / npm，可以本地构建镜像

本地：

```bash
make build-visual-search-ui

docker save visual-search-ui:local -o visual-search-ui-local.tar
scp visual-search-ui-local.tar <user>@<server>:$CDS_ROOT/
```

服务器导入：

```bash
docker load -i "$CDS_ROOT/visual-search-ui-local.tar"
docker image inspect visual-search-ui:local --format '{{.Id}}'
```

## 阶段 E：Compose overlay

### 1. GPU overlay

```bash
cd "$CDS_ROOT/source/cosmos-dataset-search/deploy/standalone"

export GPU_ID="${GPU_ID:-0}"

python3 - <<'PY'
import os
import re
from pathlib import Path

p = Path("docker-compose.gpu.yml")
s = p.read_text()

gpu = os.environ.get("GPU_ID", "0")

s, n1 = re.subn(r"(COSMOS_EMBED_DEVICE=cuda:)\d+", rf"\g<1>{gpu}", s)
s, n2 = re.subn(r"(CUDA_VISIBLE_DEVICES=)\d+", rf"\g<1>{gpu}", s)

p.write_text(s)
PY
```

确认结果

```bash
grep -E 'COSMOS_EMBED_DEVICE|CUDA_VISIBLE_DEVICES' docker-compose.gpu.yml
```

### 2. HF 缓存 overlay

CE1 加载 Q-Former 时会调用 `BertConfig.from_pretrained("bert-base-uncased")`，需要提前准备最小配置（只要 `config.json`，不需要权重）：

```bash
cd "$CDS_ROOT/source/cosmos-dataset-search"

python3 - <<'PY'
import json, os, pathlib

config = {
    "architectures": ["BertForMaskedLM"],
    "attention_probs_dropout_prob": 0.1,
    "classifier_dropout": None,
    "hidden_act": "gelu",
    "hidden_dropout_prob": 0.1,
    "hidden_size": 768,
    "initializer_range": 0.02,
    "intermediate_size": 3072,
    "layer_norm_eps": 1e-12,
    "max_position_embeddings": 512,
    "model_type": "bert",
    "num_attention_heads": 12,
    "num_hidden_layers": 12,
    "pad_token_id": 0,
    "position_embedding_type": "absolute",
    "type_vocab_size": 2,
    "use_cache": True,
    "vocab_size": 30522,
}
revision = "0000000000000000000000000000000000000000"
root = pathlib.Path(os.environ["CDS_ROOT"]) / "cache" / "hub"
for repo in ("bert-base-uncased", "bert-base-cased"):
    base = root / f"models--{repo}"
    (base / "refs").mkdir(parents=True, exist_ok=True)
    (base / "refs" / "main").write_text(revision)
    snapshot = base / "snapshots" / revision
    snapshot.mkdir(parents=True, exist_ok=True)
    (snapshot / "config.json").write_text(json.dumps(config))
PY
```

创建 `docker-compose.ce1-hf-cache.yml`：

```bash
cd "$CDS_ROOT/source/cosmos-dataset-search/deploy/standalone"

cat > docker-compose.ce1-hf-cache.yml <<EOF
services:
  cosmos-embed:
    volumes:
      - type: bind
        source: $CDS_ROOT/cache/hub
        target: /home/appuser/.cache/huggingface/hub
        read_only: true
EOF
```

### 4. 校验配置

```bash
cd "$CDS_ROOT/source/cosmos-dataset-search/deploy/standalone"

docker compose \
  -f docker-compose.build.yml \
  -f docker-compose.gpu.yml \
  -f docker-compose.ce1-hf-cache.yml \
  config --quiet
```

无输出即配置正确。

## 阶段 F：启动与验收

### 1. 启动服务

```bash
cd "$CDS_ROOT/source/cosmos-dataset-search/deploy/standalone"

sudo docker compose \
  -f docker-compose.build.yml \
  -f docker-compose.gpu.yml \
  -f docker-compose.ce1-hf-cache.yml \
  -f docker-compose.ui.yml \
  up -d --remove-orphans
```

未导入 UI 镜像时，删掉 `-f docker-compose.ui.yml`

第一次 CE1 加载模型大约需要 1–2 分钟。

### 2. 确认持久化卷已挂载

```bash
sudo docker inspect localstack --format '{{json .Mounts}}' | python3 -m json.tool | grep -A 3 localstack_data
```

应看到目标 `/var/lib/localstack`。

### 3. 健康检查

```bash
curl -fsS --noproxy '*' http://127.0.0.1:8888/health
curl -fsS --noproxy '*' http://127.0.0.1:9000/v1/health/ready
curl -fsS --noproxy '*' http://127.0.0.1:9091/healthz
curl -fsS --noproxy '*' http://127.0.0.1:8888/v1/pipelines

# 只在启用 UI 时检查
curl -fsS --noproxy '*' http://127.0.0.1:8080/dataset-search
```

## 阶段 G：初始化集合与视频导入

### 1. 创建集合

> 注意：集合的 `tags` 若为空，检索结果的 `asset_url` 会全是 `null`，网页上没有缩略图/预览，也无法「用此结果检索」。创建时务必带上 `storage-template`。

```bash
COLLECTION_NAME="cds_test"
PAYLOAD=$(COLLECTION_NAME="$COLLECTION_NAME" python3 -c '
import json, os
print(json.dumps({
    "pipeline": "cosmos_video_search_milvus",
    "name": os.environ["COLLECTION_NAME"],
    "tags": {"storage-template": "s3://cosmos-test-bucket/videos/{{filename}}"},
}))
')
RESP=$(curl -fsS --noproxy '*' -X POST \
  http://127.0.0.1:8888/v1/collections \
  -H 'Content-Type: application/json' \
  -d "$PAYLOAD")
CID=$(echo "$RESP" | python3 -c 'import sys,json; print(json.load(sys.stdin)["collection"]["id"])')
echo "CID=$CID"
```

若集合已创建且 `tags` 为 null，补配即可（不用重建索引）：

```bash
curl -fsS --noproxy '*' -X PATCH \
  "http://127.0.0.1:8888/v1/collections/$CID" \
  -H 'Content-Type: application/json' \
  -d '{"tags":{"storage-template":"s3://cosmos-test-bucket/videos/{{filename}}"}}'
```

`{{filename}}` 是占位符，运行时会被替换成视频文件名

### 2. 放入视频并上传到 S3

把 H.264 MP4 放到 `$CDS_ROOT/data` 后上传（桶由 LocalStack 初始化脚本自动创建）：

```bash
cd "$CDS_ROOT/source/cosmos-dataset-search"
source .venv/bin/activate

python3 - <<PY
import boto3
from pathlib import Path

s3 = boto3.client("s3", endpoint_url="http://localhost:4566",
                  aws_access_key_id="test", aws_secret_access_key="test",
                  region_name="us-east-1")
for p in Path("$CDS_ROOT/data").glob("*.mp4"):
    s3.upload_file(str(p), "cosmos-test-bucket", f"videos/{p.name}")
    print("uploaded", p.name)
PY
```

### 3. 入库

```bash
export AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test AWS_DEFAULT_REGION=us-east-1 AWS_ENDPOINT_URL=http://localstack:4566
export NO_PROXY=localhost,127.0.0.1,localstack no_proxy="$NO_PROXY"

ray stop --all >/dev/null 2>&1 || true

cds ingest files s3://cosmos-test-bucket/videos/ \
  --collection-id "$CID" --extensions mp4 \
  --batch-size 1 --num-workers 1 --timeout 300
```

> `--timeout` 默认 60 秒，视频导入经常不够，会抛 `ray.util.queue.Empty`。调整为 300（服务端上限 600）。

### 4. 检索验证

```bash
cds search --collection-ids "$CID" --text-query "walking" --top-k 5
```

或不用 CLI：

```bash
curl -fsS --noproxy '*' -X POST \
  "http://127.0.0.1:8888/v1/collections/$CID/search" \
  -H 'Content-Type: application/json' \
  -d '{"query":{"text":"walking"},"top_k":5,"generate_asset_url":true}' \
  | python3 -m json.tool
```

检查 `retrievals` 里的 `asset_url` 应是 `http://...` 而不是 `null`。

> `total_documents_count` 可能显示 0：那是 Milvus `num_entities` 刷新延迟，不是写入失败。
> 输入任意文本都会返回 top-k 个最近邻：系统用的是 Milvus 内积，没有相关性阈值，这是正常行为。

## 日常运维

建议设置-compose 别名：

```bash
cat >> ~/.bashrc <<'EOF'
alias cds-compose='sudo docker compose \
  -f docker-compose.build.yml \
  -f docker-compose.gpu.yml \
  -f docker-compose.ce1-hf-cache.yml \
  -f docker-compose.ui.yml'
EOF
source ~/.bashrc
```

未导入 UI 镜像时，删掉别名里最后一行 `-f docker-compose.ui.yml`。用别名必须先 `cd` 到 `deploy/standalone`，因为 `-f` 后面是相对路径。

```bash
cd "$CDS_ROOT/source/cosmos-dataset-search/deploy/standalone"
cds-compose ps
cds-compose logs -f cosmos-embed
cds-compose down && cds-compose up -d --remove-orphans   # 正常重启
```
