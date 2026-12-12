# XConnect Proxy

XConnect Proxy is a derivative of two upstream projects, [Xray-core](https://github.com/XTLS/Xray-core) and [xray-exporter](https://github.com/compassvpn/xray-exporter). It embeds Xray-core and the exporter in a single process, combining proxy services with traffic statistics, Prometheus metrics, and user activity metrics from access logs. The embedded core is currently built from the [ai-workspace-xstream Xray-core fork](https://github.com/ai-workspace-xstream/Xray-core).

The project includes its own SIGHUP configuration reload implementation, which validates the new configuration before switching the embedded Xray instance and preserves cumulative traffic counters across reloads.

Linux binaries are built with CGO disabled for amd64, arm64, and LoongArch 64-bit (loong64). The loong64 target has been cross-compiled and still requires validation on LoongArch hardware.

## Features

- Run the embedded Xray-core and exporter in a single process.
- Export runtime and traffic statistics to Prometheus, with optional per-user metrics.
- Parse Xray access logs for user activity, destination, and GeoIP metrics.
- Reload the embedded Xray configuration on SIGHUP and retain cumulative traffic counters.
- Collect and optionally push billing snapshots when configured.

## Build and releases

Release artifacts use the existing `xray-exporter-linux-<arch>` binary naming convention. Linux builds target amd64, arm64, and loong64 with `CGO_ENABLED=0`. LoongArch support is cross-compiled and has not yet been validated on hardware.

[View XConnect Proxy releases](https://github.com/ai-workspace-xstream/xconnect-proxy/releases).

To build locally with Go 1.27:

```sh
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o xray-exporter-linux-amd64 .
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -o xray-exporter-linux-arm64 .
CGO_ENABLED=0 GOOS=linux GOARCH=loong64 go build -o xray-exporter-linux-loong64 .
```

The existing container workflow targets Linux amd64, arm64, and arm/v7. Its image entrypoint is `xray-exporter`.

## Run the embedded proxy

Configure Xray using its normal configuration format. Enable `stats` and the relevant `policy` counters in the configuration to collect traffic statistics. An Xray Stats API listener is not required for embedded metrics because the exporter reads the in-memory stats manager.

```sh
# Validate the configuration.
xray-exporter run -test -c /etc/xray/config.json

# Run Xray and expose metrics on a local address.
xray-exporter run -c /etc/xray/config.json \
  -listen 127.0.0.1:9550 \
  -user-traffic-metrics
```

In `run` mode the metrics listener is disabled unless configured with `-listen`. The default metrics path is `/scrape`. Use `-log-path` to enable access-log activity metrics and `-disable-geoip-download` when GeoIP databases are managed separately. Run `xray-exporter run -h` for the full set of options.

The standalone exporter interface remains available through `xray-exporter --help` and can read statistics from an external Xray Stats API using `--xray-endpoint`.

## Configuration reload

Send SIGHUP to the running embedded process after updating its configuration. The process validates the candidate before closing the previous Xray instance. It then starts the new instance and attempts to restore the previous single-file configuration if startup fails. Existing connections can be interrupted during the switch. Traffic counter totals are carried forward across reloads.

## Prometheus

Point Prometheus at the configured listener and metrics path.

```yaml
scrape_configs:
  - job_name: xconnect-proxy
    metrics_path: /scrape
    static_configs:
      - targets: ["127.0.0.1:9550"]
```

## Available Metrics

### Runtime Metrics

| Runtime Metric   | Exposed Metric                     | Description |
| :--------------- | :--------------------------------- | :---------- |
| `uptime`         | `xray_uptime_seconds`             | Xray uptime in seconds |
| `num_goroutine`  | `xray_goroutines`                 | Number of goroutines |
| `alloc`          | `xray_memstats_alloc_bytes`       | Bytes allocated and in use |
| `total_alloc`    | `xray_memstats_alloc_bytes_total` | Total bytes allocated |
| `sys`            | `xray_memstats_sys_bytes`         | Bytes obtained from system |
| `mallocs`        | `xray_memstats_mallocs_total`     | Total number of mallocs |
| `frees`          | `xray_memstats_frees_total`       | Total number of frees |
| `num_gc`         | `xray_memstats_num_gc`            | Number of GC cycles |
| `pause_total_ns` | `xray_memstats_pause_total_ns`    | Total GC pause time |

### Traffic Statistics

| Statistic Metric                          | Exposed Metric                                                              |
| :---------------------------------------- | :-------------------------------------------------------------------------- |
| `inbound>>>tag-name>>>traffic>>>uplink`   | `xray_traffic_uplink_bytes_total{dimension="inbound",target="tag-name"}`   |
| `inbound>>>tag-name>>>traffic>>>downlink` | `xray_traffic_downlink_bytes_total{dimension="inbound",target="tag-name"}` |
| `outbound>>>tag-name>>>traffic>>>uplink`   | `xray_traffic_uplink_bytes_total{dimension="outbound",target="tag-name"}`   |
| `outbound>>>tag-name>>>traffic>>>downlink` | `xray_traffic_downlink_bytes_total{dimension="outbound",target="tag-name"}` |
| `user>>>user-email>>>traffic>>>uplink`     | `xray_traffic_uplink_bytes_total{dimension="user",target="user-email"}`    |
| `user>>>user-email>>>traffic>>>downlink`  | `xray_traffic_downlink_bytes_total{dimension="user",target="user-email"}`  |

> **Per-user traffic is opt-in.** The `dimension="user"` rows above are **not exported by default** — pass `--user-traffic-metrics` (`-u`) to enable them. Each user becomes its own series with no top-N cap, so only enable this on instances with a bounded, known set of users.

### User Activity Metrics (Log Parsing)

| Metric | Description | Labels |
| :----- | :---------- | :----- |
| `xray_unique_users` | Number of unique users active in the time window | - |
| `xray_total_connections` | Total number of connections in the time window | - |
| `xray_requested_domain_ip_total` | Total requests per domain or IP address | `target` |
| `xray_outbound_requests_total` | Total requests per outbound connection | `outbound` |
| `xray_asns_total` | Total requests per ASN | `asn`, `org` |
| `xray_countries_total` | Total requests per country | `country` |
| `xray_cities_total` | Total requests per city | `city`, `country` |

### Core Metrics

| Metric | Description |
| :----- | :---------- |
| `xray_up` | Whether the last scrape was successful (1 = success, 0 = failure) |
| `xray_scrape_duration_seconds` | Time spent scraping metrics from Xray |
| `xray_scrapes_total` | Total number of scrapes performed |

### Recommended Grafana Queries

Use these queries to visualize the new GeoIP metrics:

These series are gauges (top-N request counts since the parser started, periodically trimmed), so query the value directly rather than with `rate()`/`increase()`:

- **Top 10 ASNs**: `topk(10, sum by (asn, org) (xray_asns_total))`
- **Top 10 Countries**: `topk(10, sum by (country) (xray_countries_total))`
- **Top 10 Cities**: `topk(10, sum by (city, country) (xray_cities_total))`

## Performance & Scalability

This exporter is optimized for high-traffic proxy services:

- **Memory Efficient**: Circular buffers prevent memory leaks from connection tracking
- **High Performance**: Optimized log parsing with smart caching and buffering
- **Auto-scaling**: Buffer sizes automatically adapt to time window settings
- **Concurrent Safe**: Lock-free operations where possible, minimal lock contention
- **Production Ready**: Handles log rotation, file truncation, and network failures gracefully

## Development

Before committing, run this single command to format, vet, and build the
project. It mirrors the checks CI runs, so if it passes locally the lint gate
will pass too:

```bash
gofmt -w . && go vet ./... && go build ./...
```

- `gofmt -w .` rewrites any mis-formatted files in place
- `go vet ./...` catches common mistakes
- `go build ./...` confirms everything compiles

## Special Thanks

- <https://github.com/wi1dcard/v2ray-exporter>
