FROM fluent/fluentd:v1.19-debian-1

# install the Elasticsearch output plugin
# see https://github.com/uken/fluent-plugin-elasticsearch
USER root
RUN gem install fluent-plugin-elasticsearch --no-document
USER fluent
