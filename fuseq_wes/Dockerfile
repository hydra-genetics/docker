FROM hydragenetics/fuseq_wes:1.0.1

RUN curl -fsSL https://raw.githubusercontent.com/jonca79/FuSeq_WES/v1.0.2/fuseq_wes.py -o /FuSeq_WES/fuseq_wes.py \
  && chmod +x /FuSeq_WES/fuseq_wes.py

################## METADATA ######################
LABEL maintainer="jonas.almlof@scilifelab.uu.se"
LABEL version=1.0.2
LABEL fuseq-wes=1.0.2
LABEL r-base=4.2.1
LABEL pysam=0.18.0
LABEL python=3.10
