A community curated list of available third party Heka plugins. These plugins are not a part of the core Heka distribution. Your mileage may vary, all software comes with no guarantee (explicit or otherwise), use at your own risk, etc. etc. etc. :)

# Inputs

- Amazon Cloudwatch: https://github.com/mozilla-services/heka-mozsvc-plugins
- Amazon SNS HTTP Endpoint: https://github.com/bellycard/heka-sns-input
- File Polling Directory Input: https://github.com/michaelgibson/heka-file-polling-directory-input
- Http Directory Input: https://github.com/michaelgibson/heka-http-directory-input
- Logstreamer Directory Input: https://github.com/michaelgibson/heka-logstreamer-directory-input
- Redis PubSub: https://github.com/victorcoder/heka-redis
- Redis SandboxInput: https://github.com/nathwill/heka-redis-sandbox-io

# Decoders

- Haproxy HTTP Log Decoder: https://gist.github.com/nathwill/b7a56458b0959f62e7ac
- KV Pairs Decoder: https://gist.github.com/nathwill/0d28a63e7ff371303bf7
- Memcached Stats Decoder: https://gist.github.com/nathwill/c96df7e2236dafaffd2a
- Cisco IOS, Nexus and WLC ; and NetApp cDOT and OnCommand Balance : https://gist.github.com/sathieu/da57ff16a021af38edef
- Apache's mod_scurity : https://gist.github.com/sathieu/0d74beef1d7bd393ee09
- Stream Aggregator Splitter : https://github.com/michaelgibson/heka-stream-aggregator#streamsplitterdecoder
- Zlib: https://github.com/michaelgibson/heka-zlib#zlibdecoder

# Filters

- Configuration Management : https://github.com/michaelgibson/heka-config-manager
- Encoder Filter: https://github.com/michaelgibson/heka-encoder-filter
- Stream Aggregator Filter : https://github.com/michaelgibson/heka-stream-aggregator#streamaggregatorfilter

# Encoders

- OpenTSDB encoder: https://github.com/hynd/heka-tsutils-plugins
- Zlib : https://github.com/michaelgibson/heka-zlib#zlibencoder

# Outputs

- CEF/ArcSight: https://github.com/mozilla-services/heka-mozsvc-plugins
- Amazon Cloudwatch: https://github.com/mozilla-services/heka-mozsvc-plugins
- Amazon S3: https://github.com/uohzxela/heka-s3
- Atlassian HipChat: https://github.com/christianvozar/heka-hipchat-output
- Sentry: https://github.com/mozilla-services/heka-mozsvc-plugins
- Statsd: https://github.com/mozilla-services/heka-mozsvc-plugins
- Ganglia: https://github.com/SiftScience/heka-ganglia-output
- PostGreSQL / Redshift: https://github.com/Clever/heka-clever-plugins#postgres-output
- Prometheus:
 - https://github.com/docker-infra/heka-prometheus
 - https://github.com/davidbirdsong/heka-promethus
- Redis SandboxOutput: https://github.com/nathwill/heka-redis-sandbox-io

# Others

- Prometheus exporter for Heka dashboard : https://github.com/docker-infra/heka_exporter