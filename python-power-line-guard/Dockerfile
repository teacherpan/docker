ARG PYTHON_BASE=python:3.12-slim
FROM ${PYTHON_BASE}

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
WORKDIR /app

# OpenCV 的非 headless 安装包需要这些运行库。
RUN sed -i -E 's|https?://deb[.]debian[.]org/debian|https://mirrors.tuna.tsinghua.edu.cn/debian|g' /etc/apt/sources.list.d/debian.sources
RUN apt-get update && apt-get install -y --no-install-recommends libgl1 libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*
COPY requirements.txt ./
ARG PIP_INDEX_URL=https://pypi.tuna.tsinghua.edu.cn/simple
ARG PIP_TIMEOUT=120
ARG PIP_RETRIES=5
RUN python -m pip install --no-cache-dir \
    --index-url "$PIP_INDEX_URL" --timeout "$PIP_TIMEOUT" --retries "$PIP_RETRIES" \
    -r requirements.txt \
    && python -m pip check \
    && python -c "import cv2, flask, gunicorn, numpy, openpyxl, pydantic, scipy, timm, torch, torchvision, safetensors"
