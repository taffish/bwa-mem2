ARG BWA_MEM2_VERSION=2.3
ARG BWA_MEM2_RUNTIME_VERSION=2.2.1
ARG BWA_MEM2_LINUX_X64_SHA256=112f3a3ebf3f8c2377f52d61446ead392c4a98ecf89e7629617d3ed16f4e73cb
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

FROM debian:12-slim AS unpacker

ARG BWA_MEM2_VERSION
ARG BWA_MEM2_RUNTIME_VERSION
ARG BWA_MEM2_LINUX_X64_SHA256
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bzip2 \
            ca-certificates \
            curl; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build/bwa-mem2

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/bwa-mem2/bwa-mem2/releases/download/v${BWA_MEM2_VERSION}/bwa-mem2-${BWA_MEM2_VERSION}_x64-linux.tar.bz2" \
      -o bwa-mem2.tar.bz2; \
    echo "${BWA_MEM2_LINUX_X64_SHA256}  bwa-mem2.tar.bz2" | sha256sum -c -; \
    tar -xjf bwa-mem2.tar.bz2 --strip-components=1; \
    mkdir -p \
      /opt/bwa-mem2/bin \
      /opt/bwa-mem2/share/doc/bwa-mem2 \
      /opt/bwa-mem2/share/licenses/bwa-mem2 \
      /opt/bwa-mem2/share/provenance; \
    install -m 0755 bwa-mem2 bwa-mem2.sse41 bwa-mem2.sse42 bwa-mem2.avx bwa-mem2.avx2 bwa-mem2.avx512bw /opt/bwa-mem2/bin/; \
    install -m 0644 README.md README-ori.md NEWS.md /opt/bwa-mem2/share/doc/bwa-mem2/; \
    install -m 0644 LICENSE /opt/bwa-mem2/share/licenses/bwa-mem2/LICENSE; \
    { \
      printf 'name=bwa-mem2\n'; \
      printf 'upstream_version=%s\n' "${BWA_MEM2_VERSION}"; \
      printf 'runtime_version=%s\n' "${BWA_MEM2_RUNTIME_VERSION}"; \
      printf 'source_url=%s\n' "https://github.com/bwa-mem2/bwa-mem2/releases/download/v${BWA_MEM2_VERSION}/bwa-mem2-${BWA_MEM2_VERSION}_x64-linux.tar.bz2"; \
      printf 'source_sha256=%s\n' "${BWA_MEM2_LINUX_X64_SHA256}"; \
      printf 'native_platform=linux/amd64\n'; \
    } > /opt/bwa-mem2/share/provenance/bwa-mem2-packaging.txt

FROM debian:12-slim

ARG BWA_MEM2_RUNTIME_VERSION
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            libstdc++6 \
            zlib1g; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=unpacker /opt/bwa-mem2/bin/ /usr/local/bin/
COPY --from=unpacker /opt/bwa-mem2/share/doc/bwa-mem2/ /usr/local/share/doc/bwa-mem2/
COPY --from=unpacker /opt/bwa-mem2/share/licenses/bwa-mem2/ /usr/local/share/licenses/bwa-mem2/
COPY --from=unpacker /opt/bwa-mem2/share/provenance/ /usr/local/share/provenance/bwa-mem2/

RUN set -eux; \
    bwa-mem2 version 2>&1 | grep -Fx "${BWA_MEM2_RUNTIME_VERSION}" >/dev/null; \
    { bwa-mem2 2>&1 || true; } | grep -F "Usage: bwa-mem2 <command> <arguments>" >/dev/null; \
    { bwa-mem2 index 2>&1 || true; } | grep -F "Usage: bwa-mem2 index [-p prefix] <in.fasta>" >/dev/null; \
    { bwa-mem2 mem 2>&1 || true; } | grep -F "Usage: bwa-mem2 mem [options] <idxbase> <in1.fq> [in2.fq]" >/dev/null; \
    ldd /usr/local/bin/bwa-mem2* > /tmp/bwa-mem2-ldd.txt; \
    if grep -F "not found" /tmp/bwa-mem2-ldd.txt; then exit 1; fi; \
    rm -f /tmp/bwa-mem2-ldd.txt

RUN set -eux; \
    mkdir -p /tmp/bwa-mem2-check; \
    cd /tmp/bwa-mem2-check; \
    printf ">chr1\nACGTACGTACGTACGTACGTACGTACGTACGTACGTACGTACGTACGT\n" > ref.fa; \
    printf "@read1\nACGTACGTACGTACGTACGT\n+\nFFFFFFFFFFFFFFFFFFFF\n" > reads.fq; \
    bwa-mem2 index ref.fa >/tmp/bwa-mem2-index.log 2>&1; \
    bwa-mem2 mem ref.fa reads.fq > aln.sam 2>/tmp/bwa-mem2-mem.log; \
    grep -F "@SQ" aln.sam >/dev/null; \
    grep -F "read1" aln.sam >/dev/null; \
    cd /; \
    rm -rf /tmp/bwa-mem2-check /tmp/bwa-mem2-index.log /tmp/bwa-mem2-mem.log

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=bwa-mem2
