FROM python:3.12-slim

WORKDIR /app

# Proxy settings (override with --build-arg http_proxy=https_proxy)
ARG http_proxy=${http_proxy:-http://172.17.0.1:1087}
ARG https_proxy=${https_proxy:-http://172.17.0.1:1087}
ENV http_proxy=${http_proxy}
ENV https_proxy=${https_proxy}
# Don't proxy Docker internal networks
ENV no_proxy=qdrant,mem0,localhost,127.0.0.1

# Configure Chinese mirrors for faster downloads in China (ARM64 compatible)
# RUN sed -i 's|http://deb.debian.org|http://mirrors.aliyun.com|g' \
#     /etc/apt/sources.list.d/debian.sources && \
#     sed -i 's|https://deb.debian.org|http://mirrors.aliyun.com|g' \
#     /etc/apt/sources.list.d/debian.sources || true

# System deps for spaCy native extensions
RUN apt-get update && \
    apt-get install -y --no-install-recommends build-essential git && \
    rm -rf /var/lib/apt/lists/*

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

RUN python -m spacy download en_core_web_sm

# Allow "sagemaker" and "openai_compatible" as embedding providers in mem0's config validator
RUN sed -i 's/"aws_bedrock",/"aws_bedrock", "sagemaker", "openai_compatible",/' \
    /usr/local/lib/python3.12/site-packages/mem0/embeddings/configs.py

# History directory
RUN mkdir -p /app/history

COPY . .

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "1"]
