taf-krona 2.8.1-r2

TAFFISH wrapper for KronaTools, a toolkit for generating interactive
hierarchical HTML charts.

Krona is a web-report tool, not a noVNC desktop app. It writes static .html
files; open the result in a browser.

Usage:
  taf-krona [TAF-APP-OPTION]
  taf-krona ktImportText [OPTIONS] INPUT...
  taf-krona ktImportTaxonomy [OPTIONS] TAXONOMY_INPUT...
  taf-krona ktImportBLAST [OPTIONS] BLAST_INPUT...
  taf-krona updateTaxonomy.sh [OPTIONS] [TAXONOMY_DIR]
  taf-krona updateAccessions.sh [OPTIONS] [TAXONOMY_DIR]
  taf-krona -- [ktImportText OPTIONS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Recommended quick start:
  printf '10\tBacteria\tProteobacteria\n5\tBacteria\tFirmicutes\n' > profile.tsv
  taf-krona ktImportText -o krona.html profile.tsv

Then open krona.html in a browser.

Default command:
  The default upstream command is ktImportText, so this also works:
    taf-krona -- -o krona.html profile.tsv

  Prefer the explicit form:
    taf-krona ktImportText -o krona.html profile.tsv

  Positional-first calls such as "taf-krona profile.tsv" are interpreted by
  TAFFISH command mode as "run profile.tsv inside the container".

Upstream help:
  KronaTools commands usually print usage when run without input. There is no
  universal --help option across all kt commands.

  taf-krona ktImportText
  taf-krona ktImportTaxonomy
  taf-krona ktImportBLAST
  taf-krona updateTaxonomy.sh --help

Common commands:
  Most users start with ktImportText, ktImportTaxonomy, or ktImportBLAST.
  Other official commands installed by upstream install.pl are available
  through command mode:
    taf-krona ktImportEC ...
    taf-krona ktImportRDP ...
    taf-krona ktImportXML ...
    taf-krona ktGetLCA ...

Taxonomy and accession data:
  The image does not bundle NCBI taxonomy or accession databases. Commands
  such as ktClassifyBLAST, ktGetLCA, ktGetTaxInfo, ktImportBLAST, and
  ktImportTaxonomy need local taxonomy data.

  Build or update taxonomy data in a mounted working directory:
    taf-krona updateTaxonomy.sh /work/krona-taxonomy

  Then point taxonomy-aware commands to that directory:
    taf-krona ktImportTaxonomy -tax /work/krona-taxonomy -o taxonomy.html tax.tsv

  Accession lookup data can be built with updateAccessions.sh, but the
  database is large. Use it only when accession lookup is required:
    taf-krona updateAccessions.sh /work/krona-taxonomy

Boundaries:
  - Bundled: KronaTools scripts, Perl library, web resources, and helper tools.
  - Not bundled: NCBI taxonomy/accession databases.
  - Smoke tests are offline and do not download NCBI data.
  - Generated HTML is usually viewable offline; some links may point upstream.

Container:
  image: ghcr.io/taffish/krona:2.8.1-r2
  supported backends: apptainer, podman, docker
  supported native platforms: linux/amd64, linux/arm64

Upstream:
  project: KronaTools
  source:   https://github.com/marbl/Krona
  release:  https://github.com/marbl/Krona/releases/tag/v2.8.1
  doi: 10.1186/1471-2105-12-385
