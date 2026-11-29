# REDAXO + Apache + Fluentd + Elasticsearch + Kibana

Collects the web server logs of the REDAXO container with [Fluentd](https://www.fluentd.org/), stores them in [Elasticsearch](https://www.elastic.co/elasticsearch) and makes them searchable in [Kibana](https://www.elastic.co/kibana).

The REDAXO container uses Docker's [`fluentd` logging driver](https://docs.docker.com/engine/logging/drivers/fluentd/) to send its logs to Fluentd (tag `httpd.access`). The Fluentd configuration in [`fluentd/conf/fluent.conf`](fluentd/conf/fluent.conf) forwards them to Elasticsearch.

1. Place `docker-compose.yml` and the `fluentd/` folder in your project root.
2. Run `docker compose up -d --build` to fire up Docker.
3. Access REDAXO in your browser at [http://localhost](http://localhost)
4. Access Kibana in your browser at [http://localhost:5601](http://localhost:5601) and create a data view for the index pattern `redaxo-*`.

Elasticsearch needs some memory: make sure Docker has at least 2 GB available.

For further reading see:

* https://docs.fluentd.org/container-deployment/docker-compose
* https://github.com/fluent/fluentd-docker-image
* https://github.com/uken/fluent-plugin-elasticsearch
