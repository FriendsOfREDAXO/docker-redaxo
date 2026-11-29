FROM friendsofredaxo/redaxo:5

# install and enable the Blackfire probe for the PHP version and CPU architecture (amd64 or arm64) of the image
# see https://docs.blackfire.io/up-and-running/installation
RUN set -eux; \
  version="$(php -r 'echo PHP_MAJOR_VERSION.PHP_MINOR_VERSION;')"; \
  arch="$(dpkg --print-architecture)"; \
  curl -fsSL -A "Docker" -o /tmp/blackfire-probe.tar.gz "https://blackfire.io/api/v1/releases/probe/php/linux/${arch}/${version}"; \
  mkdir -p /tmp/blackfire; \
  tar zxpf /tmp/blackfire-probe.tar.gz -C /tmp/blackfire; \
  mv /tmp/blackfire/blackfire-*.so "$(php -r 'echo ini_get("extension_dir");')/blackfire.so"; \
  printf 'extension=blackfire.so\nblackfire.agent_socket=tcp://blackfire:8707\n' > "$PHP_INI_DIR/conf.d/blackfire.ini"; \
  rm -rf /tmp/blackfire /tmp/blackfire-probe.tar.gz
