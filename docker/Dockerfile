FROM docker.io/library/debian:12-slim@sha256:88200866dfff7ea7f5cbcb6ec7c8a701889efe6fe859fe64d6990e4b07ea4171

LABEL maintainer="taffish@163.com"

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

COPY docker/krona-data /usr/local/bin/krona-data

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
    find "${KRONA_HOME}" -type d -exec chmod 0755 '{}' +; \
    find "${KRONA_HOME}" -type f -exec chmod u+rw,go+r '{}' +; \
    find "${KRONA_HOME}/scripts" -type f -name '*.pl' -exec chmod 0755 '{}' +; \
    cd "${KRONA_HOME}"; \
    perl install.pl --prefix /usr/local; \
    chmod +x updateTaxonomy.sh updateAccessions.sh deployResources.sh; \
    chmod 0755 /usr/local/bin/krona-data; \
    ln -sf "${KRONA_HOME}/updateTaxonomy.sh" /usr/local/bin/updateTaxonomy.sh; \
    ln -sf "${KRONA_HOME}/updateAccessions.sh" /usr/local/bin/updateAccessions.sh; \
    ln -sf "${KRONA_HOME}/deployResources.sh" /usr/local/bin/deployResources.sh; \
    mkdir -p /data-install /krona-data; \
    chmod 0755 /data-install /krona-data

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
    command -v krona-data; \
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
    command -v sha256sum; \
    command -v df; \
    command -v du; \
    command -v find; \
    command -v tput; \
    command -v cat; \
    command -v cp; \
    command -v dirname; \
    command -v ln; \
    command -v mkdir; \
    command -v rm; \
    command -v rmdir; \
    command -v sed; \
    command -v uname; \
    test -z "$(find "${KRONA_HOME}" \( -name '._*' -o -name '.DS_Store' \) -print -quit)"; \
    test -z "$(find "${KRONA_HOME}" \( ! -user root -o ! -group root \) -print -quit)"; \
    test -z "$(find "${KRONA_HOME}" -type f ! -perm -004 -print -quit)"; \
    test -z "$(find "${KRONA_HOME}/scripts" -type f -name '*.pl' ! -perm -001 -print -quit)"; \
    perl -MKronaTools -e 'die $KronaTools::version unless $KronaTools::version eq q{2.8.1}; print qq{KronaTools $KronaTools::version\n}'; \
    perl -c /usr/local/bin/krona-data; \
    krona-data --help | grep -F 'krona-data install taxonomy' >/dev/null; \
    krona-data install taxonomy --offline-plan | grep -F 'no network access, downloads, or writes were performed' >/dev/null; \
    if TAFFISH_KRONA_DATA_INSTALL_MOUNTED=1 krona-data check-install-mount >/tmp/krona-mount-check.log 2>&1; then \
      cat /tmp/krona-mount-check.log >&2; \
      exit 1; \
    fi; \
    grep -F '/data-install requires an actual host bind' /tmp/krona-mount-check.log >/dev/null; \
    rm -f /tmp/krona-mount-check.log; \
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

WORKDIR /tmp

ENTRYPOINT []
CMD []

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=krona
