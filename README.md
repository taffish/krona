# KronaTools

KronaTools turns hierarchical counts, taxonomic assignments and other tabular data into interactive HTML charts.

KronaTools is developed by the [KronaTools project](https://github.com/marbl/Krona/wiki). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `krona` · `2.8.1-r3`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/krona/2.8.1-r3/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/krona) and [GHCR](https://github.com/taffish/krona/pkgs/container/krona).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**KronaTools 2.8.1** produces interactive HTML charts. Select a command after the launcher. The default importer is `ktImportText`.

- **Other importers** include `ktImportTaxonomy`, `ktImportBLAST`, `ktImportEC`, `ktImportRDP`, `ktImportKrona` and `ktImportXML`.
- **Classification and lookups** include `ktClassifyBLAST`, `ktGetLCA`, `ktGetTaxInfo` and `ktGetTaxIDFromAcc`.
- **Resources** include the upstream scripts `updateTaxonomy.sh`, `updateAccessions.sh` and `deployResources.sh`. The `krona-data` helper downloads separate taxonomy or accession snapshots.

Text charts work offline. Even a `krona-data` dry run queries NCBI metadata. The accessions installation requires 200 GiB free by default.

The `krona-data` option `--remove-downloads` deletes the verified download files used for installation.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install krona 2.8.1-r3
```

## Quick Start

Provide `profile.tsv` with a numeric magnitude followed by tab-separated hierarchy levels. Choose a writable location for `krona.html`.

```sh
taf-krona-v2.8.1-r3 ktImportText -o krona.html profile.tsv
```

Open `krona.html` in a browser to explore the standalone interactive chart.

## Usage

Create a chart from a tab-delimited hierarchy:

```sh
printf '10\tBacteria\tProteobacteria\n5\tBacteria\tFirmicutes\n2\tArchaea\n' > profile.tsv
taf-krona ktImportText -o krona.html profile.tsv
```

Open `krona.html` locally. The page includes its JavaScript and image assets
by default.

Run another packaged command:

```sh
taf-krona ktImportTaxonomy -tax /krona-data -o taxonomy.html tax.tsv
taf-krona ktImportBLAST -tax /krona-data -o blast.html blast.tsv
```

Most KronaTools commands print their upstream usage when invoked without an
input:

```sh
taf-krona ktImportText
taf-krona ktImportTaxonomy
taf-krona updateTaxonomy.sh --help
```

### Backend Usage and Capability Matrix

The app encodes the matching Docker/Podman volume and Apptainer bind arguments
in `src/main.taf`. Users select a backend and run the same installed wrapper.

| Capability | Docker | Podman | Apptainer | Validation and boundary |
| --- | --- | --- | --- | --- |
| Install into a host parent | `TAFFISH_CONTAINER_BACKEND=docker TAFFISH_KRONA_DATA_INSTALL_ROOT=HOST_PARENT taf-krona krona-data install taxonomy` | replace backend with `podman` | replace backend with `apptainer` | All three actual-bind contracts passed; installation is explicit and networked. |
| Consume a prepared root read-only | `TAFFISH_CONTAINER_BACKEND=docker TAFFISH_KRONA_DATA_PATH=HOST_SNAPSHOT taf-krona ktImportTaxonomy -tax /krona-data ...` | replace backend with `podman` | replace backend with `apptainer` | Docker/Podman wrapper and actual read-only SIF binds passed full verification and a real taxonomy chart. |
| Static HTML | ordinary wrapper invocation | ordinary wrapper invocation | ordinary wrapper invocation | Backend-neutral output; browser validation is described below. |

No backend exception applies to `2.8.1-r3`.

### Command Mode

For non-option-leading commands, `taf-krona COMMAND ...` runs that executable
inside the same container. Prefer the explicit form:

```sh
taf-krona ktImportText -o krona.html profile.tsv
```

The default upstream command is `ktImportText`, so its option-leading form is
also available:

```sh
taf-krona -- -o krona.html profile.tsv
```

Do not use `taf-krona profile.tsv`: command mode interprets the first
non-option token as an executable name.

### TAFFISH help

```sh
taf-krona-v2.8.1-r3 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/krona/2.8.1-r3/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

| Input | Meaning | Notes |
| --- | --- | --- |
| Hierarchy table | Magnitude followed by hierarchy columns | Used by `ktImportText`; exact columns depend on the selected importer. |
| Taxonomy assignment table | Query ID, taxonomy ID, and optional score/magnitude | `ktImportTaxonomy` defaults to columns 1, 2, and 3. |
| Prepared resource root | Krona `taxonomy.tab` and TAFFISH manifest | Mounted read-only at `/krona-data`. |

Importers write a standalone `.html` chart unless `-u` is deliberately used
to point at external web resources. Output files are written in the wrapper's
bound working directory.

## Technical Details

Release: [v2.8.1-r3](https://github.com/taffish/krona/tree/v2.8.1-r3) · [Package manifest](https://github.com/taffish/krona/blob/394f6df81dd0f5ed6baa576c9991a7e15df21409/taffish.toml) · Image: `ghcr.io/taffish/krona:2.8.1-r3`

<details>
<summary>Package overview</summary>

`taf-krona` packages [KronaTools](https://github.com/marbl/Krona) for
TAFFISH.

Package identity:

- name: `krona`
- command: `taf-krona`
- kind: `tool`
- version: `2.8.1-r3`
- TAFFISH app license: Apache-2.0
- upstream: [marbl/Krona](https://github.com/marbl/Krona)

</details>

<details>
<summary>What This App Packages</summary>

KronaTools turns hierarchical counts, taxonomy assignments, BLAST-like
results, EC/RDP data, and other tabular inputs into interactive HTML charts.
The default command is `ktImportText`; every command installed by upstream
`install.pl` remains available through TAFFISH command mode.

Krona is a static browser-report generator. It does not start a desktop,
noVNC session, browser service, or long-running helper.

</details>

<details>
<summary>Scope</summary>

This app supports:

- standalone interactive HTML generation with `ktImportText`;
- taxonomy, BLAST, EC, RDP, XML, and other official KronaTools import commands;
- explicit, reusable NCBI taxonomy or accession resource installation;
- native `linux/amd64` and `linux/arm64` images.

This app does not:

- bundle mutable NCBI taxonomy/accession data in the image;
- choose an accession resource family implicitly or download one during smoke;
- provide scientific validation for every upstream importer and production
  dataset.

</details>

<details>
<summary>Container Contents</summary>

- `ktImportText`: default standalone HTML importer.
- `ktImportTaxonomy`, `ktImportBLAST`, `ktImportEC`, `ktImportRDP`,
  `ktImportXML`, and the other commands linked by upstream `install.pl`.
- `updateTaxonomy.sh`, `updateAccessions.sh`, and
  `deployResources.sh`: original upstream helpers.
- `krona-data`: TAFFISH resource helper with explicit selection, server-MD5
  resolution, resumable downloads, locks, staging, checksums, manifests, and
  atomic promotion.
- Perl, curl, make, tar/gzip, ncurses `tput`, and the ordinary shell/text
  utilities invoked by the packaged scripts.

</details>

<details>
<summary>Installation notes and alternatives</summary>

```sh
taf update
taf install krona
```

To install this exact release:

```sh
taf install krona 2.8.1-r3
```

</details>

<details>
<summary>Reusable NCBI Resources</summary>

#### Resource classification

The image-immutable software release and evolving NCBI data are separate
identities. `krona-data` exposes two explicit components:

- `taxonomy`: `taxdump.tar.gz`, sufficient for taxonomy-aware importers.
- `accessions`: taxonomy plus six explicit accession2taxid members used by
  accession lookup. It is never selected by default.

The helper resolves current server MD5 values at invocation time. Each
completed installation is then frozen as
`2.8.1/snapshots/<component>-<content-id>`; its
`TAFFISH_DB_MANIFEST.json` records every source URL, MD5, size, installed
file size, and SHA-256. `current` is promoted atomically to the verified
snapshot. A changed NCBI MD5 creates a successor snapshot instead of
overwriting an old one.

#### Personal installation

```sh
krona_root="$HOME/.local/share/taffish/databases/krona"
mkdir -p "$krona_root"

TAFFISH_KRONA_DATA_INSTALL_ROOT="$krona_root" \
  taf-krona krona-data install taxonomy
```

The wrapper then discovers
`$HOME/.local/share/taffish/databases/krona/2.8.1/current` and mounts it
read-only:

```sh
taf-krona krona-data verify
taf-krona ktImportTaxonomy -tax /krona-data -o taxonomy.html tax.tsv
```

#### Exact preflight and the large accession component

```sh
taf-krona krona-data install taxonomy --dry-run
taf-krona krona-data install accessions --dry-run
taf-krona krona-data install accessions --offline-plan
```

`--dry-run` uses the network to resolve current MD5 values, source sizes, and
the planned snapshot identity, but performs no downloads or filesystem writes.
`--offline-plan` performs no network access and reports only the static
selection and disk policy.

On 2026-08-30 the accessions preflight resolved seven compressed sources
totalling 24,031,676,892 bytes (about 24.0 GB decimal), before decompression,
formatting, and merge output. The helper therefore requires 200 GiB free by
default for this component; operators should still review the live preflight.
The complete accessions build was not downloaded in this release validation,
so no claim is made that the evolving full catalog was production-validated.

#### Site-wide read-only reuse

An administrator can install once into either standard parent:

```sh
sudo mkdir -p /usr/local/share/taffish/databases/krona
sudo chown "$USER" /usr/local/share/taffish/databases/krona
TAFFISH_KRONA_DATA_INSTALL_ROOT=/usr/local/share/taffish/databases/krona \
  taf-krona krona-data install taxonomy
sudo chown -R root:root /usr/local/share/taffish/databases/krona
sudo chmod -R a+rX /usr/local/share/taffish/databases/krona
```

The other supported site parent is
`/opt/taffish/databases/krona`. Ordinary users auto-discover a complete
`current` root and receive it read-only. Site ownership commands remain an
administrator policy; the helper itself never requires runtime root.

#### Inventory, overrides, and failure behavior

```sh
taf-krona krona-data verify
taf-krona krona-data inventory
taf-krona krona-data path

TAFFISH_KRONA_DATA_PATH=/absolute/host/snapshot \
  taf-krona krona-data verify

TAFFISH_KRONA_DATA_AUTO_MOUNT=0 taf-krona ktImportText -o chart.html profile.tsv
```

An explicit incomplete path is rejected. The install marker alone is also
rejected unless `/data-install` is an actual writable host bind. Downloads
use finite retry and resume; only MD5-verified sources are promoted. A
nonblocking lock rejects concurrent installation, staging is removed after
failure, completed snapshots are checksum-verified, and prepared roots remain
shared-readable.

The original upstream update scripts are retained for compatibility, but they
do not provide this TAFFISH snapshot/manifest contract. For manual existing
roots, use `TAFFISH_KRONA_DATA_PATH` rather than writing under
`/opt/krona`. NCBI resources remain subject to NCBI data policies and any
source-database terms; the TAFFISH Apache-2.0 license does not relicense them.

</details>

<details>
<summary>Runtime Write Map</summary>

| Path | Mode | Purpose |
| --- | --- | --- |
| image root, including `/opt/krona` | read-only | Packaged software and web assets. |
| `/tmp` | disposable writable | Smoke scratch and importer temporary files. |
| wrapper working directory | writable host bind | User inputs and generated HTML. |
| `/data-install` | explicit writable host bind | Resource installation only. |
| `/krona-data` | explicit read-only host bind | Prepared taxonomy/accession consumption. |

The image does not depend on Docker `VOLUME`, runtime `chmod/chown`, or
writes into the SIF root.

</details>

<details>
<summary>Browser Report Boundary</summary>

The generated chart is a static client page, not a service. There is no port,
readiness loop, PID/PGID lifecycle, signal cleanup, noVNC chrome, or SSH path to
manage. In browser validation at 1280×720, the chart filled the available page,
the 2560×1440 canvas and controls were visible, no console warning/error was
reported, all scripts were embedded, and real pointer interaction could drill
from Root into *Escherichia coli* and return.

</details>

<details>
<summary>Testing</summary>

The manifest contains 42 `exist` checks and six `test` commands. Every exact
command passed independently in fresh, offline containers:

- Docker `linux/amd64` and `linux/arm64`: normal plus read-only-root/non-root,
  48/48 in each matrix.
- Podman `linux/arm64`: normal plus read-only-root/non-root, 48/48 in each
  matrix.
- Apptainer 1.5.3: actual read-only arm64 SIF under UID/GID 1000, 48/48; actual
  read-only amd64 SIF, 48/48.
- Docker, Podman, and Apptainer actual binds verified the resource contract;
  the complete taxonomy snapshot produced a real chart containing
  *Escherichia coli* and *Homo sapiens*.
- Browser smoke verified standalone rendering and pointer interaction.

Final candidate identities:

- arm64 OCI image:
  `sha256:9f3f9aac138ff824b984d9a23c7308e99dbd02f02e36ae4cb6df0cd23d0e2e64`
  (162,444,405 bytes).
- amd64 OCI image:
  `sha256:b18511e5b7232ffed86f47344f8f605a66cf40578c05c8a06b5311e2ef4de754`
  (137,788,119 bytes).
- arm64 SIF SHA-256:
  `3aea7dcec0c844b2dee945de03d582011de7e0d8d036932d7b51f53e3d9eee82`.
- amd64 SIF SHA-256:
  `57f92346c94e6453de64950401780151a0bca65a771871c0e07814691469039f`.
- approved backend exception: none.

The image profile leaves apt indexes and downloaded build archives absent.
KronaTools occupies about 800 KiB and `krona-data` about 20 KiB; most image
size is the pinned Debian/Perl runtime, so no safe runtime-preserving pruning
was identified.

Smoke deliberately does not contact NCBI or download the production accession
family. It is a packaging/runtime gate, not scientific validation of arbitrary
production data.

</details>

## Troubleshooting

- `Was updateTaxonomy.sh run?`: install `taxonomy`, then pass
  `-tax /krona-data`.
- `/data-install requires an actual host bind`: set
  `TAFFISH_KRONA_DATA_INSTALL_ROOT` to an existing host directory.
- Incomplete explicit root: run `krona-data verify` against a completed
  snapshot, not a staging or partial directory.
- Resource drift: run `--dry-run`; a changed server MD5 intentionally creates
  a new content-addressed snapshot.

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: BSD-like permissive license with KRONA trademark restrictions.

TAFFISH packaging files are Apache-2.0 licensed. Upstream KronaTools keeps its
BSD-like permissive license and KRONA trademark restrictions; see
`LICENSE.txt` in the image and the
[upstream repository](https://github.com/marbl/Krona).

Cite:

> Ondov BD, Bergman NH, Phillippy AM. Interactive metagenomic visualization in
> a Web browser. BMC Bioinformatics. 2011;12:385.
> DOI: [10.1186/1471-2105-12-385](https://doi.org/10.1186/1471-2105-12-385).

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
