# otel

English | [简体中文](README.zh-CN.md)

Pure-Lin OpenTelemetry SDK (W3C Trace Context, Tracing, Metrics) and OTLP/HTTP JSON v1.3 exporter for the [Lin](https://github.com/linlang-dev/lin) programming language. Requires Lin `>=0.22.0`.

## Features

- **100% Pure Lin (`[pure]`, `0 unsafe`)**: No `std.ffi`, `@Extern`, `@Link`, or `unsafe` anywhere in the package (only the pure-Lin `lin-community/tls >=0.5.0` dependency for HTTPS). Core W3C Trace Context, Tracing SDK, Metrics SDK, structured `OtelError`/`OtelErrorKind`, and OTLP/HTTP JSON v1.3 encoders are target-independent. In `0.2.3`, hot paths gained an adaptive spin+yield lock (`0` closure/slot allocations), O(1) circular ring-buffer span queue (`DrainBatchInto`), zero-alloc W3C `traceparent` parsing/formatting (`AppendTraceparent` / `FormatTraceparentInto`), single-group OTLP JSON streaming (`EncodeTracesJsonToBuilder` / `EncodeMetricsJsonToBuilder`), a zero-DOM `partialSuccess` fast path, and single-pass HTTP/1.1 request formatting.
- **Structured Errors (`OtelError` / `OtelErrorKind`)**: Core fallible APIs (`TraceId.From*`, `SpanId.From*`, `TraceState.Parse`/`Set`, `ParseTraceparent`, `OtlpValidateHeader`, `TracerProvider.FlushWith`) return structured `OtelError` (`InvalidInput`, `InvalidConfig`, `Parse`, `LimitExceeded`, `Internal`) implementing `Eq` and `ToString`.
- **W3C Trace Context Level 1 (`traceparent` & `tracestate`)**:
  - `TraceId` (16-byte / 32-char lowercase hex, rejects all-zero, CSPRNG via `std.rand`)
  - `SpanId` (8-byte / 16-char lowercase hex, rejects all-zero, CSPRNG via `std.rand`)
  - `TraceFlags` (sampled bit `0x01`, preserves unknown flag bits)
  - `TraceState` (ordered key-value list with strict W3C key/multi-tenant/value/duplicate/max-32 validation)
  - `SpanContext`, `ParseTraceparent` (v00 & forward-compatible v01..fe), `FormatTraceparent`, `InjectHeaders`, `ExtractHeaders` (case-insensitive HTTP header lookup)
- **Attributes, Resource & InstrumentationScope**:
  - Typed `AttrValue` (`Str`, `Bool`, `Int(I64)`, `Float(F64)`, `StrArray`, `IntArray`) and `Attribute`
  - `Resource` (`service.name`, `service.version`, custom attributes, `Merge`) and `InstrumentationScope`
- **Tracing API & SDK**:
  - `SpanKind` (`Internal`, `Server`, `Client`, `Producer`, `Consumer`), `SpanStatus` (`Unset`, `Ok`, `Error(msg)` with OTel precedence rules), `SpanEvent`, `SpanLink`
  - Concurrency-safe `Span` (`SetAttribute`, `AddEvent`, `RecordError`, `RecordErrorTyped`, `SetStatus`, `End`, `EndAt`) with UTC nanosecond timestamps via `std.time.SystemTime`
  - `Tracer` (`StartSpan`, `StartChildSpan`, `StartSpanFromContext`, `*WithOptions`) and `TracerProvider`
  - `Sampler` (`AlwaysOn`, `AlwaysOff`, deterministic `TraceIdRatio(F64)`)
  - `MemorySpanExporter` for testing, bounded pending queue, `DrainBatch`, `DrainAll`, and `FlushWith`
- **Metrics API & SDK**:
  - `Counter` (monotonic cumulative sum), `UpDownCounter` (non-monotonic cumulative sum), `Gauge` (last value), and `Histogram` (configurable explicit bucket boundaries with `count`, `sum`, `min`, `max`, and per-bucket `bucketCounts`)
  - `Meter`, `MeterProvider`, and `CollectMetrics()` with order-independent canonical attribute series keys
- **OTLP/HTTP JSON v1.3 Exporter (`@file:When(BuildTarget.HAS_NET)`)**:
  - Spec-compliant Protobuf-JSON encoding for `/v1/traces` (`ExportTraceServiceRequest`) and `/v1/metrics` (`ExportMetricsServiceRequest`), including uint64 nanosecond timestamps as JSON strings, lowercase hex `traceId`/`spanId`, and typed `anyValue`
  - Native `std.net` HTTP/1.1 POST transport for `http://` endpoints and pure-Lin TLS 1.3 (`lin-community/tls`) HTTP/1.1 transport for `https://` endpoints (IPv4/hostnames and bracketed IPv6 literals such as `http://[::1]:4318`) with system root CAs or `OtlpExporterConfig.WithRootCaPem()` / `WithCaPem()` (`rootCaPem` defaults to `""`, and struct literals may omit it)
  - Byte-oriented streaming reads with a compacting read buffer (no `List[U8]`/`String` per-chunk glue copies) and strict `std.json` value-type decoding for OTLP `partialSuccess` responses
  - Bounded redirect following (`301`, `302`, `307`, `308`; max 5 hops, loop detection) with cross-origin stripping of `Authorization`, `Proxy-Authorization`, `Cookie`, and `Host`. `300`, `303`, `304`, `305`, and other 3xx statuses are not followed and surface as `HttpStatus` errors without a second request (in particular, `303 See Other` never replays the POST body).
  - Custom headers (`Authorization`, tenant headers), `OtlpExporterConfig.FromEnv()` (`OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_HEADERS`), retry classification, and OTLP `partialSuccess` response parsing

## Installation

```toml
[dependencies]
"lin-community/otel" = "0.2.3"
```

Requires Lin `>=0.22.0-rc.1`. Dependency: `lin-community/tls >=0.5.0`.

```bash
lin fetch
```

## Usage

### W3C Trace Context Propagation

```lin
import otel

pub fun HandleRequest(incomingHeaders: Map[String, String]) {
	let parentCtx = otel.ExtractHeaders(incomingHeaders)
	let res = otel.Resource.New("edge-gateway").WithServiceVersion("1.0.0")
	let tp = otel.TracerProvider.New(res)
	let tracer = tp.TracerWithVersion("edge.http", "1.0.0")

	let span = tracer.StartSpanFromContextWithOptions(
		"GET /v1/orders",
		parentCtx,
		otel.SpanOptions.Default().WithKind(otel.SpanKind.Server),
	)
	defer span.End()

	let downstreamHeaders: Map[String, String] = [:]
	otel.InjectHeaders(span.Context(), downstreamHeaders)
	span.SetStatus(otel.SpanStatus.Ok)
}
```

### Tracing, Metrics & OTLP/HTTP Export

```lin
import otel

pub fun Main() -> I64 {
	let resource = otel.Resource.New("checkout-service")
		.WithServiceVersion("0.1.0")
		.WithAttribute(otel.Attribute.Str("deployment.environment", "production"))

	// Tracing
	let tp = otel.TracerProvider.New(resource).WithSampler(otel.Sampler.AlwaysOn)
	let tracer = tp.TracerWithVersion("checkout.api", "0.1.0")
	let root = tracer.StartSpanWithOptions(
		"POST /checkout",
		otel.SpanOptions.Default().WithKind(otel.SpanKind.Server),
	)
	let db = tracer.StartChildSpanWithOptions(
		"INSERT orders",
		root,
		otel.SpanOptions.Default().WithKind(otel.SpanKind.Client),
	)
	db.SetAttribute(otel.Attribute.Str("db.system", "postgresql"))
	db.AddEvent("query.done", [otel.Attribute.Int("rows", 1)])
	db.SetStatus(otel.SpanStatus.Ok)
	db.End()
	root.SetStatus(otel.SpanStatus.Ok)
	root.End()

	// Metrics
	let mp = otel.MeterProvider.New(resource)
	let meter = mp.MeterWithVersion("checkout.metrics", "0.1.0")
	let reqs = meter.Counter("http.server.requests", "Total HTTP requests", "1")
	let latency = meter.HistogramWithBounds("http.server.duration", "Request latency", "ms", [10.0, 50.0, 100.0, 500.0])
	reqs.Inc([otel.Attribute.Str("route", "/checkout")])
	latency.Record(42.5, [otel.Attribute.Str("route", "/checkout")])

	// OTLP/HTTP JSON Export (e.g. OpenTelemetry Collector on :4318)
	let exporter = otel.OtlpHttpExporter.New(
		otel.OtlpExporterConfig.New("http://127.0.0.1:4318").WithTimeoutMs(5000),
	)
	if let .Err(e) = exporter.FlushTraces(tp) {
		Println(e.Format())
		return 1
	}
	if let .Err(e) = exporter.FlushMetrics(mp) {
		Println(e.Format())
		return 1
	}
	0
}
```

## Testing

Default tests are 100% offline and include a loopback HTTP OTLP server test:

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
```

To run the encoder, tracing/metrics exporter, and loopback HTTP transport benchmarks:

```bash
lin bench . --samples 5 --time 200ms
```

### Benchmarks (`Lin 0.22.0-rc.1`, Apple M6 `aarch64-macos`, `samples=5, time=200ms`)

| Benchmark | `0.2.2` Baseline | `0.2.3` | Speedup | Alloc / Op (`0.2.2` → `0.2.3`) |
| --- | ---: | ---: | ---: | --- |
| `BenchBatchQueueDrainLargeInto` (new reusable `DrainBatchInto`) | `481.0 us` | **`8.8 us`** | **54.66x** | `1.1 MB / 182` → **`0 B / 0`** |
| `BenchParseOtlpPartialSuccess` | `2.3 us` | **`248.6 ns`** | **9.25x** | `1.5 KB / 8` → **`0 B / 0`** |
| `BenchTraceparentParseAndFormatInto` (new `FormatTraceparentInto`) | `590.8 ns` | **`197.3 ns`** | **2.99x** | `112 B / 2` → **`0 B / 0`** |
| `BenchTraceparentParseAndFormat` | `590.8 ns` | **`252.2 ns`** | **2.34x** | `112 B / 2` → **`65 B / 1`** |
| `BenchBuildOtlpHttpRequestBytesInto` (reusable `List[U8]`) | `886.3 ns` | **`478.7 ns`** | **1.85x** | `496 B / 3` → **`0 B / 0`** |
| `BenchEncodeTracesJsonSmallBatchToBuilder` (`32` spans, reusable `StringBuilder`) | `38.5 us` | **`23.7 us`** | **1.62x** | `32.2 KB / 29` → **`0 B / 0`** |
| `BenchEncodeTracesJsonLargeBatchToBuilder` (`256` spans, reusable `StringBuilder`) | `136.6 us` | **`87.0 us`** | **1.57x** | `114.2 KB / 29` → **`0 B / 0`** |
| `BenchEncodeTracesJsonSmallBatch` (`32` spans) | `38.5 us` | **`25.2 us`** | **1.53x** | `32.2 KB / 29` → **`15.3 KB / 2`** |
| `BenchEncodeTracesJsonLargeBatch` (`256` spans) | `136.6 us` | **`91.0 us`** | **1.50x** | `114.2 KB / 29` → **`66.3 KB / 2`** |
| `BenchEncodeMetricsJsonToBuilder` (reusable `StringBuilder`) | `3.6 us` | **`2.4 us`** | **1.50x** | `2.1 KB / 9` → **`0 B / 0`** |
| `BenchFormatOtlpHttp11Head` | `745.6 ns` | **`523.7 ns`** | **1.42x** | `305 B / 4` → **`256 B / 1`** |
| `BenchBatchQueueDrainLarge` (`2048` spans / `64`-span batches) | `481.0 us` | **`352.6 us`** | **1.36x** | `1.1 MB / 182` → **`771.2 KB / 101`** |
| `BenchEncodeMetricsJson` | `3.6 us` | **`2.7 us`** | **1.33x** | `2.1 KB / 9` → **`1.0 KB / 2`** |
| `BenchBuildOtlpHttpRequestBytes` | `886.3 ns` | **`731.7 ns`** | **1.21x** | `496 B / 3` → **`368 B / 2`** |
| `BenchLoopbackHttpOtlpExport` (`16` spans over TCP loopback) | `96.9 us` | **`86.6 us`** | **1.12x** | `47.6 KB / 72` → **`41.5 KB / 40`** |

To also execute the live OpenTelemetry Collector integration test against a local OTLP/HTTP Collector (e.g. `otel/opentelemetry-collector` listening on `:14318`):

```bash
LIN_OTEL_TEST_ENDPOINT=http://127.0.0.1:14318 lin test --no-cache
```

## Behavior Notes

- **Sampling**: `Sampler.ShouldSample` is parent-based when a valid remote/local parent `SpanContext` is supplied; otherwise the configured `AlwaysOn` / `AlwaysOff` / `TraceIdRatio` policy applies.
- **Shutdown & flushing**: `TracerProvider.Shutdown()` drops pending spans (counted in `DroppedCount()`), rejects subsequent spans, and makes `FlushWith`/`FlushTraces` no-ops returning `0`. Failed export batches are requeued into the provider instead of being lost.
- **HTTP headers**: Header names/values containing CR/LF are rejected with `InvalidConfig` (header injection guard).
- **HTTPS transport**: Pure-Lin TLS 1.3 over `lin-community/tls` (no subprocess, temp files, or shell). Certificate chain and hostname verification are always enabled; custom CA PEM bundles can be supplied with `WithRootCaPem()`/`WithCaPem()`. `OtlpExporterConfig.rootCaPem` defaults to `""` (system root store) and may be omitted when constructing the struct literally. Timeouts default to 10s when `timeoutMs <= 0`. Plain HTTP and HTTPS both use the same byte-buffered response reader; IPv6 literals are bracketed in URLs, `Host` headers, and origin keys.
- **Redirects & limits**: `http://` and `https://` requests follow only `301`, `302`, `307`, and `308` redirects (up to 5 hops) with relative/absolute `Location` resolution and loop detection, preserving the POST method and payload. `300`, `303`, `304`, `305`, and other 3xx responses are treated as non-success responses and returned as `HttpStatus` errors without issuing a follow-up request; `303 See Other` is deliberately not followed so the OTLP POST body is never replayed to a `GET`. Any scheme/host/port change strips `Authorization`, `Proxy-Authorization` (matched case-insensitively), `Cookie`, and `Host`; safe headers and POST payloads are preserved. Response headers are limited to 64 KiB and bodies to 1 MiB; followable redirect response bodies are not buffered.
- **Environment variables**: `OtlpExporterConfig.FromEnv()` supports `OTEL_EXPORTER_OTLP_ENDPOINT` (including `http://[::1]:4318`), `OTEL_EXPORTER_OTLP_HEADERS` (values URL-decoded), and `OTEL_EXPORTER_OTLP_TIMEOUT` (ms).
- **Metric conflicts & cardinality**: Registering the same metric name with a different instrument type is recorded in `Meter.Conflicts()` / `ConflictCount()`; each instrument type is registered under its own type-disambiguated key so both instruments' series are still collected without data loss. Series per instrument are capped at `MAX_SERIES_PER_INSTRUMENT` (2000), with overflow counted by `DroppedSeries()`.
- **Randomness**: If the OS CSPRNG is unavailable, ID generation falls back to `std.rand.Rng` and increments `RandomFallbackCount()` for observability. The provider hook `SecureRandomBytesWith` is public so callers can inject/observe custom entropy sources.

## License

Apache-2.0
