# REDAXO + Blackfire

Profile REDAXO with [Blackfire](https://blackfire.io/). The `redaxo` image is extended with the Blackfire PHP probe, the `blackfire` container runs the agent.

1. Place `docker-compose.yml` and the `docker/` folder in your project root.
2. Replace the empty `BLACKFIRE_*` values in `docker-compose.yml` with your credentials from [blackfire.io/my/settings/credentials](https://blackfire.io/my/settings/credentials).
3. Run `docker compose up -d --build` to fire up Docker.
4. Access REDAXO in your browser at [http://localhost](http://localhost) and start profiling with the Blackfire browser extension or CLI.
