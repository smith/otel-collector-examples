# Elastic OpenTelemetry collector example

This repository has a Docker Compose setup for running an Elastic Agent OpenTelemetry Collector.

Includes:

- Elastic Agent collector
- Weaver live-check against Elastic and OpenTelemetry semantic conventions
- nginx setup based on the [Proxy and CORS configuration](https://www.elastic.co/docs/reference/opentelemetry/edot-sdks/browser/proxy-cors) recommended for Opentelemetry RUM use.

It's designed to run against a Kibana development instance, so the otel collector is set up to send to host.docker.internal:9200.

To run, have a `yarn es serverless` or local ES instance running in docker.

Create an API key, then run:

```
env ELASTICSEARCH_API_KEY=<YOUR API KEY> docker compose up -d
```

This will start the otel collector in docker with shared 4317/4318 ports. Any OTLP data sent there should end up in Elasticsearch. A local nginx instance will be exposed on port 14318. Requests sent to this endpoint from a browser will be proxied to the collector.

The collector also sends traces, metrics, and logs to Weaver v0.29.0 for live
checking after the `elasticapm` processor. Two services share the `weaver`
network alias; run only one at a time:

- `weaver_otel_v1` runs by default against OpenTelemetry semantic conventions
  v1.39.0 (v1 schema).
- `weaver_elastic_v2` defaults to `scale: 0` and uses the published
[Elastic combined registry 0.1.0](https://smith.github.io/elastic-semantic-conventions/schemas/combined/0.1.0)
  (ECS, Elastic APM, and OpenTelemetry, v2 schema). Its dependency locations
  are configured in [weaver.toml](./weaver.toml).

Switch to Elastic:

```sh
docker compose up -d --scale weaver_otel_v1=0 --scale weaver_elastic_v2=1
```

Switch back to OpenTelemetry:

```sh
docker compose up -d --scale weaver_otel_v1=1 --scale weaver_elastic_v2=0
```

Findings identify the active checker with `service.name` set to its service name.
Weaver downloads the registry at startup, so it needs internet access.
Findings are emitted as OTLP logs through a
separate collector receiver and sent to Elasticsearch; they are not sent back
to Weaver. Search for `weaver.live_check.finding` or `weaver.finding.id` in
the logs. The Weaver exporter uses the collector's normal queue and retry
behavior, so telemetry can be dropped from live checking if Weaver is
unavailable for long enough.
