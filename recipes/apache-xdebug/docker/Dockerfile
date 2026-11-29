FROM friendsofredaxo/redaxo:5

# install and enable Xdebug via PIE (PHP Installer for Extensions), the successor of PECL
# see https://github.com/php/pie
# hint: PIE is only mounted for this step, so it is not part of the final image
# hint: the digest is what Docker enforces, the tag is for documentation
RUN --mount=type=bind,from=ghcr.io/php/pie:1.6.1-bin@sha256:2ca18ec63249ff2d8b9936afeea88ab2e9225041980c16b7ad99ce0fccb014a6,source=/pie,target=/usr/local/bin/pie \
    set -eux; \
    PIE_WORKING_DIRECTORY="$(mktemp -d)"; export PIE_WORKING_DIRECTORY; \
    pie install --no-interaction xdebug/xdebug; \
    rm -rf "$PIE_WORKING_DIRECTORY" /root/.composer /tmp/pie_*; \
    { \
        echo 'xdebug.mode = develop,debug'; \
        echo 'xdebug.start_with_request = trigger'; \
        echo 'xdebug.client_host = host.docker.internal'; \
    } > /usr/local/etc/php/conf.d/90-xdebug.ini
