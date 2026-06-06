# taf-krona

TAFFISH wrapper for [KronaTools](https://github.com/marbl/Krona), a toolkit for
generating interactive hierarchical HTML charts for metagenomic classifications,
taxonomy profiles, BLAST-style outputs, EC annotations, RDP classifications, and
other tabular summaries.

Krona is a browser-based report generator rather than a long-running GUI
service. The packaged commands create static `.html` charts that can be opened
locally or served by any web server.

## Installation

Install from the public TAFFISH Hub index:

```sh
taf update
taf install krona
```

Install the exact release:

```sh
taf install krona 2.8.1-r2
```

For local testing before publication:

```sh
taf install --from .
```

## Usage

Show TAFFISH app help:

```sh
taf-krona --help
```

Show the TAFFISH package version:

```sh
taf-krona --version
```

Create a minimal Krona chart from a tab-delimited lineage table:

```sh
printf '10\tBacteria\tProteobacteria\n5\tBacteria\tFirmicutes\n2\tArchaea\n' > profile.tsv
taf-krona ktImportText -o krona.html profile.tsv
```

Open `krona.html` in a browser.

The default upstream command is `ktImportText`, but explicit command mode is
usually clearer:

```sh
taf-krona ktImportText -o krona.html profile.tsv
taf-krona -- -o krona.html profile.tsv
```

Avoid positional-first default calls such as `taf-krona profile.tsv`, because
TAFFISH command mode will treat the first non-option argument as an executable
inside the container.

## Included Commands

The container installs KronaTools with upstream `install.pl` and exposes the
official `kt...` commands:

```text
ktClassifyBLAST
ktClassifyHits
ktGetContigMagnitudes
ktGetLCA
ktGetLibPath
ktGetTaxIDFromAcc
ktGetTaxInfo
ktImportBLAST
ktImportDiskUsage
ktImportEC
ktImportFCP
ktImportGalaxy
ktImportHits
ktImportKrona
ktImportMETAREP-BLAST
ktImportMETAREP-EC
ktImportMGRAST
ktImportPhymmBL
ktImportRDP
ktImportRDPComparison
ktImportTaxonomy
ktImportText
ktImportXML
updateTaxonomy.sh
updateAccessions.sh
deployResources.sh
```

KronaTools commands usually print usage when run without input:

```sh
taf-krona ktImportText
taf-krona ktImportTaxonomy
taf-krona ktImportBLAST
taf-krona updateTaxonomy.sh --help
```

## Taxonomy And Accession Data

Some KronaTools commands require a local NCBI taxonomy database:

```text
ktClassifyBLAST
ktGetLCA
ktGetTaxInfo
ktImportBLAST
ktImportTaxonomy
ktImportMETAREP-BLAST
```

The core TAFFISH image does not bundle this database. Build it in a mounted
working directory when needed:

```sh
taf-krona updateTaxonomy.sh /work/krona-taxonomy
taf-krona ktImportTaxonomy -tax /work/krona-taxonomy -o taxonomy.html tax.tsv
```

Accession-to-taxonomy lookup is larger. Upstream documents
`updateAccessions.sh` as requiring about 16 GB of disk space plus scratch space
at the time of writing. This database is not bundled; build it only for
workflows that need accession lookup:

```sh
taf-krona updateAccessions.sh /work/krona-taxonomy
```

## Package

```text
name: krona
command: taf-krona
version: 2.8.1-r2
kind: tool
image: ghcr.io/taffish/krona:2.8.1-r2
upstream: KronaTools v2.8.1
runtime version: KronaTools 2.8.1
```

## Container

The container image is built from `docker/Dockerfile`. It starts from
`debian:12-slim`, installs lightweight Perl and shell runtime dependencies,
downloads the official `KronaTools-2.8.1.tar` release asset, verifies the
SHA-256 checksum, installs the upstream command symlinks with `install.pl`, and
keeps the KronaTools source/resources under `/opt/krona/KronaTools`.

The r2 Dockerfile extracts the upstream tarball without preserving archive
owners or permissions, removes macOS AppleDouble metadata files such as `._*`,
and normalizes `/opt/krona/KronaTools` ownership to `root:root`. This avoids
rootless Podman pull failures caused by unusual UID/GID values embedded in the
official release tarball.

The image includes:

```text
KronaTools Perl scripts and libraries
Krona JavaScript/image resources for standalone HTML charts
perl
bash
curl
make
tar/gzip/gunzip
ncurses tput
```

The image is built for:

```text
linux/amd64
linux/arm64
```

## Web Report Boundary

Krona is packaged here as a command-line report generator. There is no noVNC
helper, fixed port, or long-running service. Users run a `kt...` command, write
an HTML file, then open that file with a browser or serve it with their own web
server.

Generated charts are standalone by default and include the Krona JavaScript and
image resources. Some help/logo links inside the page may still point to
upstream web pages.

## Smoke

The TAFFISH metadata declares Docker smoke checks that verify:

```text
exist: ktImportText, ktImportTaxonomy, ktImportBLAST, ktClassifyBLAST,
       ktImportEC, ktImportRDP, ktImportKrona, ktImportXML, ktGetLCA,
       ktGetTaxInfo, ktGetTaxIDFromAcc, updateTaxonomy.sh,
       updateAccessions.sh, deployResources.sh, perl, curl, make,
       tar, gzip, gunzip, awk, grep, cut, sort, md5sum, du, find, tput, sh, bash
test:  KronaTools Perl module reports version 2.8.1
test:  KronaTools files contain no macOS metadata files and no non-root
       owner/group metadata
test:  ktImportText and ktImportTaxonomy usage banners report 2.8.1
test:  updateTaxonomy.sh help is available
test:  ktImportText creates a real standalone HTML chart from a tiny profile
test:  ktImportTaxonomy fails clearly when the taxonomy database is absent
```

Smoke tests are offline and do not download NCBI taxonomy or accession data.

## Upstream

```text
project: KronaTools
homepage: https://github.com/marbl/Krona/wiki
source: https://github.com/marbl/Krona
release: https://github.com/marbl/Krona/releases/tag/v2.8.1
download: https://github.com/marbl/Krona/releases/download/v2.8.1/KronaTools-2.8.1.tar
license: BSD-like permissive license with KRONA trademark restrictions
citation: Ondov, Bergman, and Phillippy. 2011
doi: 10.1186/1471-2105-12-385
pmid: 21961884
```

The TAFFISH app repository itself remains Apache-2.0 licensed; the upstream
KronaTools license and trademark conditions apply to the packaged software.
