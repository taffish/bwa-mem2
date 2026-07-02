# bwa-mem2

`bwa-mem2` packages BWA-MEM2 for TAFFISH.

Package identity:

- name: `bwa-mem2`
- command: `taf-bwa-mem2`
- kind: `tool`
- version: `2.3-r1`
- container image: `ghcr.io/taffish/bwa-mem2:2.3-r1`
- TAFFISH app license: Apache-2.0
- upstream: [bwa-mem2/bwa-mem2](https://github.com/bwa-mem2/bwa-mem2)
- upstream release: [v2.3](https://github.com/bwa-mem2/bwa-mem2/releases/tag/v2.3)
- packaged upstream asset: `bwa-mem2-2.3_x64-linux.tar.bz2`
- runtime version command: `bwa-mem2 version` reports `2.2.1`

## What This App Packages

BWA-MEM2 is the next version of the BWA-MEM short-read alignment algorithm. It
keeps the same core command style as BWA-MEM while using SIMD-optimized
executables for faster mapping on x86_64 systems.

This TAFFISH app packages the official upstream `v2.3` x64 Linux release asset
and keeps all upstream SIMD executables:

- `bwa-mem2`
- `bwa-mem2.sse41`
- `bwa-mem2.sse42`
- `bwa-mem2.avx`
- `bwa-mem2.avx2`
- `bwa-mem2.avx512bw`

The top-level `bwa-mem2` dispatcher chooses the appropriate SIMD executable at
runtime. The upstream `v2.3` binary still prints `2.2.1` from
`bwa-mem2 version`; this app treats the GitHub release tag and checked
release asset as the packaging version, and records the runtime version
separately.

## Scope

This app supports:

- building BWA-MEM2 indices with `bwa-mem2 index`
- single-end and paired-end read alignment with `bwa-mem2 mem`
- the official x86_64 SIMD dispatch binaries from the upstream release
- plain and zlib-supported compressed sequence inputs accepted by upstream

This app does not:

- package the original `bwa` command; use `taf-bwa` for BWA-backtrack,
  BWA-SW, or original BWA-MEM workflows
- provide native `linux/arm64` binaries
- bundle reference genomes, prebuilt indices, SAM/BAM post-processing tools,
  or read QC tools

## Container Contents

- `bwa-mem2`: upstream dispatcher and default command
- `bwa-mem2.sse41`, `bwa-mem2.sse42`, `bwa-mem2.avx`,
  `bwa-mem2.avx2`, `bwa-mem2.avx512bw`: upstream SIMD-specific executables
- runtime libraries: Debian glibc, `libstdc++6`, and `zlib1g`
- upstream `README.md`, `README-ori.md`, `NEWS.md`, and `LICENSE`
- provenance file recording the upstream asset URL, SHA256, runtime version,
  and native platform

## Usage

Because this is a TAFFISH tool app with automatic command mode, the safest way
to call BWA-MEM2 subcommands is to name the upstream executable explicitly:

```sh
taf-bwa-mem2 bwa-mem2 index reference.fa
taf-bwa-mem2 bwa-mem2 mem reference.fa reads.fq > aligned.sam
taf-bwa-mem2 bwa-mem2 mem reference.fa reads_R1.fq reads_R2.fq > paired.sam
```

Access wrapper help:

```sh
taf-bwa-mem2 --help
taf-bwa-mem2 --version
```

Access upstream usage and version:

```sh
taf-bwa-mem2
taf-bwa-mem2 bwa-mem2
taf-bwa-mem2 bwa-mem2 index
taf-bwa-mem2 bwa-mem2 mem
taf-bwa-mem2 bwa-mem2 version
```

BWA-MEM2 is not a conventional `--help` CLI. The upstream help path is usage
output from `bwa-mem2`, `bwa-mem2 index`, or `bwa-mem2 mem`, so
`taf-bwa-mem2 bwa-mem2 index ...` and `taf-bwa-mem2 bwa-mem2 mem ...` are the
recommended forms for normal work.

## Command Mode

`taf-bwa-mem2 bwa-mem2 ...` runs the upstream executable inside the same
container. This is important because `index` and `mem` are BWA-MEM2
subcommands, not standalone executables. Do not write `taf-bwa-mem2 index ...`;
automatic command mode would try to run a container command named `index`.

## Inputs

| Input | Meaning | Notes |
| --- | --- | --- |
| reference FASTA | Genome or target sequence used for indexing and mapping | Run `bwa-mem2 index` before mapping. |
| FASTQ/FASTA reads | Single-end or paired-end reads | Accepted formats follow upstream BWA-MEM2 behavior. |
| read group string | Optional SAM read group metadata | Pass with `-R` to `bwa-mem2 mem`. |

## Output Notes

`bwa-mem2 index` writes index files next to the reference FASTA unless `-p` is
used. `bwa-mem2 mem` writes SAM to stdout unless `-o` is used. Downstream BAM
conversion, sorting, indexing, duplicate marking, and variant calling should be
done by dedicated tools or TAFFISH flows.

BWA-MEM2 index files are tied to BWA-MEM2's index structure. Upstream notes that
indices from older structures should be rebuilt for current releases.

## Resources, Databases, and Platform

No database or reference genome is bundled. Users provide references and reads.
Large references can require substantial RAM and disk for indexing and mapping.
Upstream documentation notes that human-scale indices are roughly 10 GB with the
current compressed index structure.

The packaged upstream asset is native `linux/amd64` only. On an arm64 host,
Docker or Podman can run this app through amd64 emulation; `src/main.taf`
declares `--platform linux/amd64` for Docker and Podman. This is emulation, not
native arm64 support. Apptainer use requires an x86_64-compatible environment.

## Boundaries

This app focuses on the official BWA-MEM2 command. It does not include:

- the original `bwa` executable or BWA helper scripts
- `samtools`, `sambamba`, `picard`, `gatk`, or other downstream SAM/BAM tools
- reference genomes or prebuilt indices
- `numactl` tuning helpers or benchmark datasets from the upstream README

## Troubleshooting

- If `bwa-mem2 mem` cannot find an index, run
  `taf-bwa-mem2 bwa-mem2 index reference.fa` first, or pass the index prefix
  used with `-p`.
- If an arm64 host reports platform warnings, confirm that Docker or Podman
  amd64 emulation is available. The app itself is not native arm64.
- If `bwa-mem2 --help` says `unknown command '--help'`, use
  `taf-bwa-mem2 bwa-mem2`, `taf-bwa-mem2 bwa-mem2 index`, or
  `taf-bwa-mem2 bwa-mem2 mem` for upstream usage text.
- If `bwa-mem2 version` reports `2.2.1`, that is the upstream binary's runtime
  version string in the official `v2.3` asset, not a TAFFISH packaging mistake.

## Testing

The smoke test covers:

- all packaged BWA-MEM2 executables exist
- upstream usage output for the dispatcher, `index`, and `mem`
- runtime version command output (`2.2.1` from the upstream `v2.3` binary)
- dynamic library resolution for the dispatcher and SIMD executables
- a tiny offline `index` plus `mem` run that produces a SAM header and read
  record

The smoke test does not benchmark speed, validate alignment accuracy on
production datasets, or exercise human-scale reference memory behavior.

## License and Citation

TAFFISH app packaging: Apache-2.0.

Upstream BWA-MEM2 is distributed under the MIT license. The upstream citation is:

Vasimuddin Md, Sanchit Misra, Heng Li, Srinivas Aluru. Efficient
Architecture-Aware Acceleration of BWA-MEM for Multicore Systems. IEEE
Parallel and Distributed Processing Symposium (IPDPS), 2019.
https://doi.org/10.1109/IPDPS.2019.00041
