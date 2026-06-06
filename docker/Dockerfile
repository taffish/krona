FROM debian:12-slim

ENV DEBIAN_FRONTEND=noninteractive

ARG KRONA_VERSION=2.8.1
ARG KRONA_TARBALL_SHA256=f3ab44bf172e1f846e8977c7443d2e0c9676b421b26c50e91fa996d70a6bfd10

RUN apt-get -o Acquire::Retries=5 update \
 && apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
      bash \
      ca-certificates \
      curl \
      gzip \
      make \
      ncurses-bin \
      perl \
      tar \
 && rm -rf /var/lib/apt/lists/*

ENV KRONA_HOME=/opt/krona/KronaTools
ENV PERL5LIB=/opt/krona/KronaTools/lib
ENV PATH=/opt/krona/KronaTools:/usr/local/bin:${PATH}

RUN set -eux; \
    curl --http1.1 -fSL --retry 5 --retry-delay 5 --retry-all-errors \
      -o /tmp/KronaTools-${KRONA_VERSION}.tar \
      "https://github.com/marbl/Krona/releases/download/v${KRONA_VERSION}/KronaTools-${KRONA_VERSION}.tar"; \
    echo "${KRONA_TARBALL_SHA256}  /tmp/KronaTools-${KRONA_VERSION}.tar" | sha256sum -c -; \
    mkdir -p /opt/krona; \
    tar --no-same-owner --no-same-permissions \
      -xf /tmp/KronaTools-${KRONA_VERSION}.tar -C /opt/krona; \
    rm -f /tmp/KronaTools-${KRONA_VERSION}.tar; \
    find /opt/krona \( -name '._*' -o -name '.DS_Store' \) -delete; \
    mv "/opt/krona/KronaTools-${KRONA_VERSION}" "${KRONA_HOME}"; \
    chown -R root:root "${KRONA_HOME}"; \
    cd "${KRONA_HOME}"; \
    perl install.pl --prefix /usr/local; \
    chmod +x updateTaxonomy.sh updateAccessions.sh deployResources.sh; \
    ln -sf "${KRONA_HOME}/updateTaxonomy.sh" /usr/local/bin/updateTaxonomy.sh; \
    ln -sf "${KRONA_HOME}/updateAccessions.sh" /usr/local/bin/updateAccessions.sh; \
    ln -sf "${KRONA_HOME}/deployResources.sh" /usr/local/bin/deployResources.sh

RUN set -eux; \
    command -v ktImportText; \
    command -v ktImportTaxonomy; \
    command -v ktImportBLAST; \
    command -v ktClassifyBLAST; \
    command -v ktGetLCA; \
    command -v ktGetTaxInfo; \
    command -v ktGetTaxIDFromAcc; \
    command -v updateTaxonomy.sh; \
    command -v updateAccessions.sh; \
    command -v deployResources.sh; \
    command -v perl; \
    command -v curl; \
    command -v make; \
    command -v tar; \
    command -v gzip; \
    command -v gunzip; \
    command -v awk; \
    command -v grep; \
    command -v cut; \
    command -v sort; \
    command -v md5sum; \
    command -v du; \
    command -v find; \
    command -v tput; \
    test -z "$(find "${KRONA_HOME}" \( -name '._*' -o -name '.DS_Store' \) -print -quit)"; \
    test -z "$(find "${KRONA_HOME}" \( ! -user root -o ! -group root \) -print -quit)"; \
    perl -MKronaTools -e 'die $KronaTools::version unless $KronaTools::version eq q{2.8.1}; print qq{KronaTools $KronaTools::version\n}'; \
    ktImportText 2>&1 | grep -F "KronaTools ${KRONA_VERSION} - ktImportText" >/dev/null; \
    ktImportTaxonomy 2>&1 | grep -F "KronaTools ${KRONA_VERSION} - ktImportTaxonomy" >/dev/null; \
    updateTaxonomy.sh --help | grep -F "updateTaxonomy.sh [options...]" >/dev/null; \
    tmp="$(mktemp -d)"; \
    cd "$tmp"; \
    printf '10\tBacteria\tProteobacteria\n5\tBacteria\tFirmicutes\n2\tArchaea\n' > profile.tsv; \
    ktImportText -o chart.html profile.tsv >/tmp/krona-build-smoke.log 2>&1; \
    test -s chart.html; \
    grep -F '<node name="Proteobacteria">' chart.html >/dev/null; \
    grep -F 'Javascript must be enabled to view this page.' chart.html >/dev/null; \
    rm -rf "$tmp" /tmp/krona-build-smoke.log

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=krona
