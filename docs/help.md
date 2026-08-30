taf-krona 2.8.1-r3

Generate standalone interactive Krona HTML charts from hierarchy, taxonomy,
BLAST, EC, RDP, XML, and related tabular inputs.

Quick start:
  printf '10\tBacteria\tProteobacteria\n5\tBacteria\tFirmicutes\n' > profile.tsv
  taf-krona ktImportText -o krona.html profile.tsv

Open krona.html in a browser.

Command mode:
  taf-krona ktImportText [OPTIONS] INPUT...
  taf-krona ktImportTaxonomy [OPTIONS] TAXONOMY_INPUT...
  taf-krona ktImportBLAST [OPTIONS] BLAST_INPUT...
  taf-krona -- [ktImportText OPTIONS...]

Use the explicit command form when the first argument is an input path.
KronaTools commands usually print upstream usage when run without input:
  taf-krona ktImportText
  taf-krona ktImportTaxonomy
  taf-krona updateTaxonomy.sh --help

Taxonomy setup:
  krona_root="$HOME/.local/share/taffish/databases/krona"
  mkdir -p "$krona_root"
  TAFFISH_KRONA_DATA_INSTALL_ROOT="$krona_root" \
    taf-krona krona-data install taxonomy

The personal 2.8.1/current snapshot is then mounted read-only automatically:
  taf-krona krona-data verify
  taf-krona ktImportTaxonomy -tax /krona-data -o taxonomy.html tax.tsv

Resource preflight:
  taf-krona krona-data install taxonomy --dry-run
  taf-krona krona-data install accessions --dry-run
  taf-krona krona-data install accessions --offline-plan

--dry-run resolves current NCBI MD5 values and sizes without downloading or
writing. Accessions is explicit, includes taxonomy, and defaults to a 200 GiB
free-space check; review its live preflight before installation.

Resource inspection:
  taf-krona krona-data verify
  taf-krona krona-data inventory
  taf-krona krona-data path

Use a specific completed host snapshot:
  TAFFISH_KRONA_DATA_PATH=/absolute/host/snapshot \
    taf-krona krona-data verify

Disable discovery for a run:
  TAFFISH_KRONA_DATA_AUTO_MOUNT=0 \
    taf-krona ktImportText -o krona.html profile.tsv

Backend-specific resource use:
  Docker:
    TAFFISH_CONTAINER_BACKEND=docker TAFFISH_KRONA_DATA_INSTALL_ROOT="$krona_root" \
      taf-krona krona-data install taxonomy
  Podman:
    TAFFISH_CONTAINER_BACKEND=podman TAFFISH_KRONA_DATA_INSTALL_ROOT="$krona_root" \
      taf-krona krona-data install taxonomy
  Apptainer:
    TAFFISH_CONTAINER_BACKEND=apptainer TAFFISH_KRONA_DATA_INSTALL_ROOT="$krona_root" \
      taf-krona krona-data install taxonomy

The wrapper maps the install parent to writable /data-install and a completed
snapshot to read-only /krona-data on all three validated backends. The host
parent must already exist. Do not write databases under /opt/krona.

Immediate failures:
  "Was updateTaxonomy.sh run?": install taxonomy and add -tax /krona-data.
  "/data-install requires an actual host bind": set the install-root variable.
  "missing or incomplete": select a completed snapshot with taxonomy.tab and
  TAFFISH_DB_MANIFEST.json.

Key output:
  Importers write a standalone .html file in the bound working directory.
  Using an upstream -u URL makes the chart depend on that external resource.

Wrapper options:
  taf-krona --help       Show this installed-app help.
  taf-krona --version    Show wrapper identity.
  taf-krona --compile    Print generated wrapper shell.
  taf-krona -- ...       Pass option-leading arguments to default ktImportText.

More help:
  https://github.com/marbl/Krona/wiki
