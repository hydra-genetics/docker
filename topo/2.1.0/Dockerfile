# TOPO tissue-of-origin classifier (https://github.com/viktorlj/tissue-classifier)
# Code at a pinned commit and the model bundles (primary and CNA-free fallback) are baked in. TOPO v2.1.0
# uses the v2.0.0 model bundles (MODEL_VERSION), which are downloaded from that release.
# Python dependencies are the versions in the repository's uv.lock, with CPU-only torch
# (TOPO runs on CPU outside macOS, so the CUDA wheels are left out).
# vcf2maf-py converts the pipeline VCFs to MAF. The UCSC hg38ToHg19 chain is included so that
# hg38 input can be lifted over offline; TOPO_LIFTOVER_CHAIN points to it.
ARG VERSION=2.1.0

FROM python:3.13-slim-bookworm

ARG VERSION
ARG TOPO_COMMIT=460d6a615ecc31306e861e909847c409f18e0f83
ARG MODEL_VERSION=2.0.0
ARG TORCH_VERSION=2.14.1
ARG UV_VERSION=0.13.10
ARG VCF2MAF_PY_VERSION=0.1.3

################## METADATA ######################
LABEL maintainer="jonas.almlof@scilifelab.uu.se"
LABEL version=${VERSION}
LABEL topo=${VERSION}
LABEL topo-commit=${TOPO_COMMIT}
LABEL topo-models=${MODEL_VERSION}

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# hadolint ignore=DL3008
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl git procps \
    && rm -rf /var/lib/apt/lists/* \
    && pip install --no-cache-dir uv==${UV_VERSION} \
    && git clone https://github.com/viktorlj/tissue-classifier.git /opt/tissue-classifier \
    && git -C /opt/tissue-classifier checkout ${TOPO_COMMIT} \
    && rm -rf /opt/tissue-classifier/.git

WORKDIR /opt/tissue-classifier

RUN uv export --frozen --no-hashes --no-emit-project --no-dev -o /tmp/requirements.txt \
    && grep -v -E '^(torch|triton|nvidia-)' /tmp/requirements.txt > /tmp/requirements.cpu.txt \
    && pip install --no-cache-dir torch==${TORCH_VERSION} --index-url https://download.pytorch.org/whl/cpu \
    && pip install --no-cache-dir -r /tmp/requirements.cpu.txt \
    && pip install --no-cache-dir --no-deps -e . \
    && pip install --no-cache-dir vcf2maf-py==${VCF2MAF_PY_VERSION} \
    && rm /tmp/requirements*.txt \
    && base=https://github.com/viktorlj/tissue-classifier/releases/download/v${MODEL_VERSION} \
    && curl -fsSLO ${base}/SHA256SUMS.txt \
    && curl -fsSLO ${base}/primary_50pct_blend.tar.gz \
    && curl -fsSLO ${base}/fallback_without_cna.tar.gz \
    && sha256sum -c SHA256SUMS.txt \
    && tar -xzf primary_50pct_blend.tar.gz \
    && tar -xzf fallback_without_cna.tar.gz \
    && rm -f ./*.tar.gz SHA256SUMS.txt \
    && chmod -R a+rX /opt/tissue-classifier \
    && mkdir -p /opt/liftover \
    && curl -fsSL -o /opt/liftover/hg38ToHg19.over.chain.gz \
        https://hgdownload.soe.ucsc.edu/goldenPath/hg38/liftOver/hg38ToHg19.over.chain.gz \
    && gzip -t /opt/liftover/hg38ToHg19.over.chain.gz \
    && chmod -R a+rX /opt/liftover

ENV MPLCONFIGDIR=/tmp/matplotlib
ENV TOPO_LIFTOVER_CHAIN=/opt/liftover/hg38ToHg19.over.chain.gz
