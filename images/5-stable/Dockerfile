FROM php:8.4-apache

# install persistent packages (they won’t get purged afterwards)
RUN set -eux; \
  apt-get update; \
  apt-get install -y --quiet --no-install-recommends \
    ghostscript \
    git \
    locales \
    unzip \
  ; \
  rm -rf /var/lib/apt/lists/*

# generate locales
RUN set -eux; \
  echo "de_DE.UTF-8 UTF-8" >> /etc/locale.gen; \
  echo "en_GB.UTF-8 UTF-8" >> /etc/locale.gen; \
  echo "es_ES.UTF-8 UTF-8" >> /etc/locale.gen; \
  echo "it_IT.UTF-8 UTF-8" >> /etc/locale.gen; \
  echo "nl_NL.UTF-8 UTF-8" >> /etc/locale.gen; \
  echo "pt_BR.UTF-8 UTF-8" >> /etc/locale.gen; \
  echo "sv_SE.UTF-8 UTF-8" >> /etc/locale.gen; \
  locale-gen

# install PHP extensions
# PIE (PHP Installer for Extensions) replaces PECL, which is no longer available in PHP 8.6
# see https://github.com/php/pie
# hint: PIE is only mounted for this step, so it is not part of the final image
# hint: PIE is pinned to version 1.6.1; the digest is what Docker enforces, the tag is for documentation
# to update, get the digest of the new version with `docker buildx imagetools inspect ghcr.io/php/pie:<version>-bin`
RUN --mount=type=bind,from=ghcr.io/php/pie:1.6.1-bin@sha256:2ca18ec63249ff2d8b9936afeea88ab2e9225041980c16b7ad99ce0fccb014a6,source=/pie,target=/usr/local/bin/pie \
  set -ex; \
  \
  # mark packages as being manually installed
  # see https://manpages.debian.org/stretch/apt/apt-mark.8.en.html
  savedAptMark="$(apt-mark showmanual)"; \
  \
  # install via apt-get
  # see https://manpages.debian.org/stretch/apt/apt-get.8.en.html
  apt-get update; \
  apt-get install -y --quiet --no-install-recommends \
    libfreetype6-dev \
    libjpeg-dev \
    libmagickwand-dev \
    libonig-dev \
    libpng-dev \
    libwebp-dev \
    libavif-dev \
    libzip-dev \
  ; \
  # install and configure via docker-php-ext
  # see https://github.com/docker-library/docs/tree/master/php#how-to-install-more-php-extensions
  docker-php-ext-configure gd \
    --with-freetype \
    --with-jpeg \
    --with-webp \
    --with-avif \
  ; \
  # hint: mbstring is no longer compiled into the official image as of PHP 8.6
  # in earlier versions it is already built in, so there it only adds an unused shared module (about 1 MB)
  docker-php-ext-install -j "$(nproc)" \
    exif \
    gd \
    intl \
    mbstring \
    pdo_mysql \
    zip \
  ; \
  # install imagick via PIE (this also enables the extension)
  # hint: the latest release (3.8.1) does not compile with PHP 8.6, so we pin the master branch to a commit that includes the fix
  # TODO: switch to the next release (3.8.2 or later) as soon as it is available
  # https://github.com/Imagick/imagick/issues/804
  # hint: use a temporary working directory for PIE and remove it and the Composer cache afterwards
  PIE_WORKING_DIRECTORY="$(mktemp -d)"; export PIE_WORKING_DIRECTORY; \
  pie install --no-interaction "imagick/imagick:dev-master#55ed2e9fda264395636a2e27e51f31673f5566ab"; \
  rm -rf "$PIE_WORKING_DIRECTORY" /root/.composer /tmp/pie_*; \
  \
  # reset apt-mark's "manual" list so that "purge --auto-remove" will remove all build dependencies
  # see https://github.com/docker-library/wordpress/blob/master/Dockerfile.template
  apt-mark auto '.*' > /dev/null; \
  apt-mark manual $savedAptMark; \
  ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so \
    | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }' \
    | sort -u \
    | xargs -r dpkg-query --search \
    | cut -d: -f1 \
    | sort -u \
    | xargs -rt apt-mark manual; \
  \
  apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; \
  rm -rf /var/lib/apt/lists/*

# install composer
COPY --from=composer:2 /usr/bin/composer /usr/local/bin/composer

# enable OPcache (PHP < 8.5) and use recommended settings
# see https://secure.php.net/manual/en/opcache.installation.php
RUN set -eux; \
  # enable opcache >>>
  docker-php-ext-enable opcache; \
  # <<< enable opcache
  { \
    echo 'opcache.memory_consumption=128'; \
    echo 'opcache.interned_strings_buffer=8'; \
    echo 'opcache.max_accelerated_files=4000'; \
    echo 'opcache.revalidate_freq=2'; \
  } > /usr/local/etc/php/conf.d/opcache-recommended.ini

# enable apache modules
RUN set -eux; \
  a2enmod expires headers rewrite ssl

# create mount point for web root
VOLUME /var/www/html

# fetch REDAXO, validate checksum and extract to tmp folder
RUN set -e; \
  curl -fsSL --retry 3 -o redaxo.zip https://github.com/redaxo/redaxo/releases/download/5.21.6/redaxo_5.21.6.zip; \
  echo "efc5f39151c52114700b040a075b93736e711921f846932966adb90e429e2dff *redaxo.zip" | sha256sum -c -; \
  unzip -oq redaxo.zip -d /usr/src/redaxo; \
  rm redaxo.zip; \
  chown -R www-data:www-data /usr/src/redaxo

# copy and run entrypoint
COPY --chmod=0755 docker-entrypoint.sh /usr/local/bin/
ENTRYPOINT ["docker-entrypoint.sh"]

# run CMD
CMD ["apache2-foreground"]
