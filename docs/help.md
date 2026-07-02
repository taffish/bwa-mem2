bwa-mem2 2.3-r1

Purpose:
  TAFFISH wrapper for BWA-MEM2, the SIMD-optimized next version of BWA-MEM
  for short-read alignment.

Usage:
  taf-bwa-mem2 --help
  taf-bwa-mem2 --version
  taf-bwa-mem2 bwa-mem2
  taf-bwa-mem2 bwa-mem2 index reference.fa
  taf-bwa-mem2 bwa-mem2 mem reference.fa reads.fq > aligned.sam
  taf-bwa-mem2 bwa-mem2 mem reference.fa reads_R1.fq reads_R2.fq > paired.sam

Common workflows:
  taf-bwa-mem2 bwa-mem2 index reference.fa
  taf-bwa-mem2 bwa-mem2 mem -t 8 reference.fa reads.fq > aligned.sam
  taf-bwa-mem2 bwa-mem2 mem -t 8 reference.fa reads_R1.fq reads_R2.fq > paired.sam
  taf-bwa-mem2 bwa-mem2 mem -R '@RG\tID:sample1\tSM:sample1' reference.fa reads.fq > aligned.sam

Packaged commands:
  bwa-mem2             Upstream dispatcher and default BWA-MEM2 command
  bwa-mem2.sse41       Upstream SSE4.1 executable
  bwa-mem2.sse42       Upstream SSE4.2 executable
  bwa-mem2.avx         Upstream AVX executable
  bwa-mem2.avx2        Upstream AVX2 executable
  bwa-mem2.avx512bw    Upstream AVX512BW executable

Upstream help and version:
  taf-bwa-mem2
  taf-bwa-mem2 bwa-mem2
  taf-bwa-mem2 bwa-mem2 index
  taf-bwa-mem2 bwa-mem2 mem
  taf-bwa-mem2 bwa-mem2 version

Important command-mode note:
  BWA-MEM2 uses subcommands such as index and mem. Use:
    taf-bwa-mem2 bwa-mem2 index ...
    taf-bwa-mem2 bwa-mem2 mem ...
  Do not use taf-bwa-mem2 index ..., because automatic command mode would try
  to run a container executable named index.

Inputs:
  reference.fa       Reference FASTA for index and mem
  reads.fq           Single-end FASTQ/FASTA reads
  reads_R1/R2.fq     Paired-end FASTQ/FASTA reads
  -R STR             Optional SAM read group string for mem

Key outputs:
  *.0123, *.bwt.2bit.64, *.pac, *.ann, *.amb
                     Index files written beside the reference or -p prefix
  aligned.sam        SAM alignment output from mem, usually on stdout

Platform and resources:
  This app packages the official upstream v2.3 x64 Linux binary asset and is
  native linux/amd64 only. Docker and Podman are configured to request
  linux/amd64 automatically; arm64 hosts use amd64 emulation, not native arm64.
  No reference genome or prebuilt index is bundled. Large references require
  substantial RAM and disk.

Runtime version note:
  The official v2.3 binary asset reports 2.2.1 from bwa-mem2 version. The app
  version follows the upstream v2.3 release tag and checked release asset; the
  runtime version string is documented and smoke-tested separately.

Boundaries:
  Original bwa, samtools, BAM sorting/indexing, variant calling, reference
  genomes, benchmark datasets, and numactl tuning helpers are not bundled.
  Use dedicated TAFFISH apps or flows for downstream SAM/BAM processing.

Detailed documentation:
  https://github.com/taffish/bwa-mem2
  https://github.com/bwa-mem2/bwa-mem2
  https://github.com/bwa-mem2/bwa-mem2/releases/tag/v2.3

Wrapper options:
  taf-bwa-mem2 --help       Show this TAFFISH help.
  taf-bwa-mem2 --version    Show TAFFISH wrapper version.
  taf-bwa-mem2 --compile    Compile the TAFFISH wrapper.
  taf-bwa-mem2 --           Stop parsing TAFFISH wrapper options.

Notes:
  Upstream BWA-MEM2 does not use a conventional --help flag; use the upstream
  usage commands listed above instead.
