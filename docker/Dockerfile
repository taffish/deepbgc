ARG DEEPBGC_BASE_PLATFORM=linux/amd64
FROM --platform=${DEEPBGC_BASE_PLATFORM} python:3.7.17-slim-bullseye@sha256:603879aeff06df23f0d392a19f7ce02aa85e14e6b4d25fd9647b116e0cb93467

ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security
ARG PIP_INDEX_URL=https://pypi.org/simple

LABEL maintainer="taffish@163.com"

ENV DEBIAN_FRONTEND=noninteractive
ENV PIP_INDEX_URL=${PIP_INDEX_URL}
ENV PIP_NO_CACHE_DIR=1

COPY docker/requirements-runtime.txt /tmp/deepbgc-requirements-runtime.txt

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list; \
    apt-get -o Acquire::Retries=5 update; \
    apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
      ca-certificates \
      grep \
      hmmer \
      prodigal \
      sed \
    ; \
    rm -rf /var/lib/apt/lists/*

RUN set -eux; \
    python -m pip install --upgrade \
      pip==23.3.2 \
      setuptools==59.8.0 \
      wheel==0.42.0; \
    python -m pip install --retries 10 --timeout 60 \
      -r /tmp/deepbgc-requirements-runtime.txt; \
    rm -f /tmp/deepbgc-requirements-runtime.txt

RUN set -eux; \
    command -v deepbgc >/dev/null; \
    command -v hmmscan >/dev/null; \
    command -v hmmpress >/dev/null; \
    command -v hmmbuild >/dev/null; \
    command -v prodigal >/dev/null; \
    deepbgc --help 2>&1 | grep -F "version 0.1.31" >/dev/null; \
    deepbgc pipeline --help 2>&1 | grep -F "Run DeepBGC pipeline" >/dev/null; \
    deepbgc prepare --help 2>&1 | grep -F "Prepare genomic sequence" >/dev/null; \
    deepbgc download --help 2>&1 | grep -F "Download trained models" >/dev/null; \
    python -c 'import deepbgc, tensorflow as tf, keras, hmmlearn; from hmmlearn import hmm; from deepbgc.models.hmm import DiscreteHMM, GeneBorderHMM, ClusterFinderHMM; print(deepbgc.__version__, tf.__version__, keras.__version__, hmmlearn.__version__, hmm.MultinomialHMM.__name__, DiscreteHMM.__name__, GeneBorderHMM.__name__, ClusterFinderHMM.__name__)' 2>&1 \
      | grep -Fx "0.1.31 1.15.4 2.2.4 0.2.6 MultinomialHMM DiscreteHMM GeneBorderHMM ClusterFinderHMM" >/dev/null; \
    python -c 'import numpy as np, pandas as pd; from deepbgc.models.hmm import DiscreteHMM; model=DiscreteHMM()._construct_model(np.array([0.9,0.1]), np.array([[0.9,0.1],[0.1,0.9]]), np.array([[0.8,0.2,0.5],[0.2,0.8,0.5]]), {"PF00001":0,"PF00002":1}); pred=model.predict(pd.DataFrame({"pfam_id":["PF00001","PF00002","PF99999"]})); assert len(pred)==3; assert pred.notnull().all(); print("deepbgc-hmm-ok", round(float(pred.iloc[0]), 6))' 2>&1 \
      | grep -F "deepbgc-hmm-ok" >/dev/null; \
    hmmscan -h 2>&1 | grep -F "# HMMER 3.3.2" >/dev/null; \
    hmmpress -h 2>&1 | grep -F "# HMMER 3.3.2" >/dev/null; \
    hmmbuild -h 2>&1 | grep -F "# HMMER 3.3.2" >/dev/null; \
    prodigal -v 2>&1 | grep -Fx "Prodigal V2.6.3: February, 2016" >/dev/null

RUN set -eux; \
    tmp=/tmp/taf-deepbgc-pipeline-check; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp/data/common"; \
    printf '%s\n' \
      '# STOCKHOLM 1.0' \
      '#=GF ID TAFFISH_SMOKE' \
      '#=GF AC PF99999.1' \
      'seed1 MKTAYIAKQRQISFVKSHFSRQDILD' \
      'seed2 MKTAYIAKQRQISFVKSHFSRQDILD' \
      '//' \
      > "$tmp/seed.sto"; \
    hmmbuild "$tmp/data/common/Pfam-A.31.0.hmm" "$tmp/seed.sto" > "$tmp/hmmbuild.log" 2>&1; \
    hmmpress "$tmp/data/common/Pfam-A.31.0.hmm" > "$tmp/hmmpress.log" 2>&1; \
    printf 'PF99999\tCL9999\tTAFFISH\tTAFFISH_SMOKE\tTAFFISH smoke Pfam profile\n' \
      > "$tmp/data/common/Pfam-A.31.0.clans.tsv"; \
    printf '>prot1\nMKTAYIAKQRQISFVKSHFSRQDILD\n' > "$tmp/protein.fa"; \
    DEEPBGC_DOWNLOADS_DIR="$tmp/data" \
      deepbgc pipeline --protein --no-detector --no-classifier --minimal-output \
        -o "$tmp/out" "$tmp/protein.fa" \
        > "$tmp/run.log" 2>&1; \
    test -s "$tmp/out/out.full.gbk"; \
    test -s "$tmp/out/out.antismash.json"; \
    test -s "$tmp/out/README.txt"; \
    grep -F "PF99999.1" "$tmp/out/out.full.gbk" >/dev/null; \
    grep -F '"version": "0.1.31"' "$tmp/out/out.antismash.json" >/dev/null; \
    rm -rf "$tmp"

RUN set -eux; \
    tmp=/tmp/taf-deepbgc-missing-data-check; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp"; \
    printf '>prot1\nMKTAYIAKQRQISFVKSHFSRQDILD\n' > "$tmp/protein.fa"; \
    if deepbgc prepare --protein --output-tsv "$tmp/out.tsv" "$tmp/protein.fa" > "$tmp/run.log" 2>&1; then \
      cat "$tmp/run.log" >&2; \
      exit 1; \
    fi; \
    grep -F "Pfam-A.31.0.hmm" "$tmp/run.log" >/dev/null; \
    grep -F 'Use "deepbgc download"' "$tmp/run.log" >/dev/null; \
    test ! -s "$tmp/out.tsv"; \
    rm -rf "$tmp"

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=deepbgc
