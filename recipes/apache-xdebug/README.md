# REDAXO + Apache + Xdebug

1. Place `docker-compose.yml` and the `docker/` folder in your project root.
2. Run `docker compose up -d --build` to fire up Docker.
3. Access REDAXO in your browser at [http://localhost](http://localhost)

Xdebug is installed via [PIE](https://github.com/php/pie) and configured in `docker/Dockerfile`:

- `xdebug.start_with_request = trigger`: Xdebug only starts a debug session on request, i.e. with the `XDEBUG_SESSION` cookie/GET parameter. Use a browser extension like [Xdebug helper](https://github.com/mac-cain13/xdebug-helper-for-chrome) to set it.
- `xdebug.client_host = host.docker.internal`: Xdebug connects to your IDE on the host machine (default port 9003). On Linux you may need to add `extra_hosts: ["host.docker.internal:host-gateway"]` to the `redaxo` service.
