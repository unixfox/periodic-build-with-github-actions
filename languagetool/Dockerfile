# meyay/languagetool with the en + fr ngram models and the fasttext
# language-identification model baked in, so the pod no longer needs an
# init container that re-downloads ~10 GB on every restart.
#
# LT_TAG follows meyay/languagetool tags (e.g. 6.8-15) and is reused as-is for
# our own image tag.
ARG LT_TAG=6.8-15

# Data is architecture independent: fetch it once on the build platform and
# share the resulting layers between amd64 and arm64.
FROM --platform=$BUILDPLATFORM debian:13 AS fetch
SHELL ["/bin/bash", "-o", "pipefail", "-c"]
ARG RIPUNZIP_VERSION=2.0.4
ARG NGRAMS_EN_URL=https://languagetool.org/download/ngram-data/ngrams-en-20150817.zip
ARG NGRAMS_FR_URL=https://languagetool.org/download/ngram-data/ngrams-fr-20150913.zip
ARG FASTTEXT_URL=https://dl.fbaipublicfiles.com/fasttext/supervised-models/lid.176.bin
ARG FASTTEXT_SHA256=7e69ec5451bc261cc7844e49e4792a85d7f09c06789ec800fc4a44aec362764e

RUN set -eux; \
    apt-get update; \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends ca-certificates wget aria2; \
    wget -q "https://github.com/GoogleChrome/ripunzip/releases/download/v${RIPUNZIP_VERSION}/ripunzip_${RIPUNZIP_VERSION}-1_$(dpkg --print-architecture).deb" -O /tmp/ripunzip.deb; \
    dpkg -i /tmp/ripunzip.deb; \
    rm -rf /tmp/ripunzip.deb /var/lib/apt/lists/*

# One RUN per language: the zip is deleted in the same step so it never ends
# up in a layer, and peak disk usage on the runner stays bounded.
RUN set -eux; \
    mkdir -p /ngrams; cd /ngrams; \
    aria2c -x 16 -s 16 -q -o fr.zip "${NGRAMS_FR_URL}"; \
    ripunzip unzip-file fr.zip; \
    rm fr.zip; \
    test -d fr/3grams

RUN set -eux; \
    cd /ngrams; \
    aria2c -x 16 -s 16 -q -o en.zip "${NGRAMS_EN_URL}"; \
    ripunzip unzip-file en.zip; \
    rm en.zip; \
    test -d en/3grams

# dl.fbaipublicfiles.com's TLS cert expired 2026-11-11, so skip cert checks
# but pin the known sha256.
RUN set -eux; \
    mkdir -p /fasttext; \
    wget -q --no-check-certificate -O /fasttext/lid.176.bin "${FASTTEXT_URL}"; \
    echo "${FASTTEXT_SHA256}  /fasttext/lid.176.bin" | sha256sum -c -

FROM meyay/languagetool:${LT_TAG}

# One layer per ngram directory to keep individual layers (en/3grams is the
# biggest at ~10 GB) as small as possible for pushes/pulls.
COPY --link --chown=783:783 --from=fetch /ngrams/fr/1grams /ngrams/fr/1grams
COPY --link --chown=783:783 --from=fetch /ngrams/fr/2grams /ngrams/fr/2grams
COPY --link --chown=783:783 --from=fetch /ngrams/fr/3grams /ngrams/fr/3grams
COPY --link --chown=783:783 --from=fetch /ngrams/en/1grams /ngrams/en/1grams
COPY --link --chown=783:783 --from=fetch /ngrams/en/2grams /ngrams/en/2grams
COPY --link --chown=783:783 --from=fetch /ngrams/en/3grams /ngrams/en/3grams
COPY --link --chown=783:783 --from=fetch /fasttext/lid.176.bin /fasttext/lid.176.bin

# Models are already present: the entrypoint must not try to download anything.
ENV langtool_languageModel=/ngrams \
    langtool_fasttextModel=/fasttext/lid.176.bin \
    download_ngrams_for_langs=none
