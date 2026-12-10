FROM rocker/r-ver:4.4.2

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# hadolint ignore=DL3008
RUN apt-get update && apt-get install --no-install-recommends -y \
    git \
    libbz2-dev \
    libcurl4-openssl-dev \
    liblzma-dev \
    libpng-dev \
    libssl-dev \
    libxml2-dev \
    zlib1g-dev \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* \
    && R -e "options(timeout = 3000); \
    install.packages(c('BiocManager', 'remotes', 'optparse', 'jsonlite', 'randomForest')); \
    BiocManager::install(c('Biostrings', 'biomaRt', 'GenomeInfoDb', 'GenomicRanges', 'IRanges', 'Rsamtools', \
    'S4Vectors', 'SummarizedExperiment', 'VariantAnnotation', 'BSgenome', \
    'BSgenome.Hsapiens.UCSC.hg19', 'BSgenome.Hsapiens.UCSC.hg38'), ask = FALSE, update = FALSE); \
    install.packages(c('data.table', 'ggplot2', 'patchwork', 'stringr', 'httr'))" \
    && rm -rf /tmp/*

WORKDIR /opt/JumbleCNV
RUN git clone https://github.com/ClinSeq/JumbleCNV.git . && \
    git checkout d8bd64fd1f8b6581186ee5e39f062c1973d75753 && \
    R CMD INSTALL --no-multiarch --without-keep.source . && \
    R -e "library(JumbleCNV)" && \
    mkdir -p /JumbleCNV && \
    cp inst/scripts/jumble-*.R /JumbleCNV/ && \
    chmod +x /JumbleCNV/jumble-*.R && \
    rm -rf .git /tmp/*

WORKDIR /JumbleCNV
ENV PATH="/JumbleCNV:${PATH}"

################## METADATA ######################
LABEL maintainer="jonas.almlöf@scilifelab.uu.se"
LABEL version=0.99.0
LABEL jumblecnv=0.99.0
LABEL r-base=4.4.2
