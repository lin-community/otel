# otel

[English](README.md) | **简体中文**

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言的纯 Lin OpenTelemetry SDK（W3C Trace Context、Tracing、Metrics）与 OTLP/HTTP JSON 导出器。要求 Lin `>=0.22.0`。

## 功能特性

- **100% 纯 Lin（`[pure]`，`0 unsafe`）**：包内无 `std.ffi`、`@Extern`、`@Link` 或 `unsafe`（仅依赖纯 Lin 的 `lin-community/tls >=0.5.0` 提供 HTTPS 支持）。核心 W3C Trace Context、Tracing SDK、Metrics SDK、结构化 `OtelError`/`OtelErrorKind` 以及 OTLP/HTTP JSON 编码器均与目标平台无关。`0.2.3` 对核心热路径进行了深度优化：自适应自旋+让出锁（0 闭包/槽位分配）、O(1) 环形缓冲 span 队列（`DrainBatchInto`）、零分配 W3C `traceparent` 解析/格式化（`AppendTraceparent` / `FormatTraceparentInto`）、单组 OTLP JSON 直写快路径（`EncodeTracesJsonToBuilder` / `EncodeMetricsJsonToBuilder`）、零 DOM `partialSuccess` 快速解析以及单遍 HTTP/1.1 请求头拼装。
- **结构化错误（`OtelError` / `OtelErrorKind`）**：核心可失败 API（`TraceId.From*`、`SpanId.From*`、`TraceState.Parse`/`Set`、`ParseTraceparent`、`OtlpValidateHeader`、`TracerProvider.FlushWith`）统一返回结构化 `OtelError`（`InvalidInput`、`InvalidConfig`、`Parse`、`LimitExceeded`、`Internal`），实现 `Eq` 与 `ToString`。
- **W3C Trace Context Level 1（`traceparent` 与 `tracestate`）**：
  - `TraceId`（16 字节 / 32 位小写十六进制，拒绝全零，通过 `std.rand` 使用 CSPRNG 生成）
  - `SpanId`（8 字节 / 16 位小写十六进制，拒绝全零，通过 `std.rand` 使用 CSPRNG 生成）
  - `TraceFlags`（sampled 位 `0x01`，保留未知标志位）
  - `TraceState`（有序键值对列表，严格执行 W3C key/multi-tenant/value/重复键/最多 32 项校验）
  - `SpanContext`、`ParseTraceparent`（兼容基础格式与前向兼容格式）、`FormatTraceparent`、`InjectHeaders`、`ExtractHeaders`（大小写不敏感 HTTP 请求头查找）
- **Attributes、Resource 与 InstrumentationScope**：
  - 强类型 `AttrValue`（`Str`、`Bool`、`Int(I64)`、`Float(F64)`、`StrArray`、`IntArray`）与 `Attribute`
  - `Resource`（`service.name`、`service.version`、自定义属性、`Merge`）与 `InstrumentationScope`
- **Tracing API 与 SDK**：
  - `SpanKind`（`Internal`、`Server`、`Client`、`Producer`、`Consumer`）、`SpanStatus`（`Unset`、`Ok`、`Error(msg)`，遵循 OTel 优先级规则）、`SpanEvent`、`SpanLink`
  - 并发安全的 `Span`（`SetAttribute`、`AddEvent`、`RecordError`、`RecordErrorTyped`、`SetStatus`、`End`、`EndAt`），通过 `std.time.SystemTime` 记录 UTC 纳秒时间戳
  - `Tracer`（`StartSpan`、`StartChildSpan`、`StartSpanFromContext`、`*WithOptions`）与 `TracerProvider`
  - `Sampler`（`AlwaysOn`、`AlwaysOff`、确定性 `TraceIdRatio(F64)`）
  - 面向测试的 `MemorySpanExporter`、有界待发送队列、`DrainBatch`、`DrainAll` 与 `FlushWith`
- **Metrics API 与 SDK**：
  - `Counter`（单调累加和）、`UpDownCounter`（非单调累加和）、`Gauge`（最新值）以及 `Histogram`（可配置显式桶边界，记录 `count`、`sum`、`min`、`max` 与各桶 `bucketCounts`）
  - `Meter`、`MeterProvider` 与 `CollectMetrics()`，使用顺序无关的规范化属性序列键
- **OTLP/HTTP JSON 导出器（`@file:When(BuildTarget.HAS_NET)`）**：
  - 符合规范的 Protobuf-JSON 编码，覆盖 `/v1/traces`（`ExportTraceServiceRequest`）与 `/v1/metrics`（`ExportMetricsServiceRequest`），uint64 纳秒时间戳编码为 JSON 字符串，小写十六进制 `traceId`/`spanId` 以及强类型 `anyValue`
  - 原生 `std.net` HTTP/1.1 POST 传输（`http://`）与纯 Lin TLS 1.3（`lin-community/tls`）HTTP/1.1 传输（`https://`），支持 IPv4/主机名及带方括号 IPv6 字面量（如 `http://[::1]:4318`），支持系统根 CA 或 `OtlpExporterConfig.WithRootCaPem()` / `WithCaPem()`（`rootCaPem` 默认为 `""`，结构体字面量可省略）
  - 面向字节的流式读取与压缩式读缓冲区（避免按块拷贝拼接 `List[U8]`/`String`），并使用严格的 `std.json` 值类型解码解析 OTLP `partialSuccess` 响应
  - 有界重定向跟随（`301`、`302`、`307`、`308`；最多 5 跳，带环检测），跨源时自动剥离 `Authorization`、`Proxy-Authorization`、`Cookie` 与 `Host`。`300`、`303`、`304`、`305` 及其他 3xx 状态码不跟随重定向，直接作为 `HttpStatus` 错误返回而不发出二次请求（尤其确保 `303 See Other` 绝不会重放 POST 请求体）。
  - 自定义请求头（`Authorization`、租户头）、`OtlpExporterConfig.FromEnv()`（`OTEL_EXPORTER_OTLP_ENDPOINT`、`OTEL_EXPORTER_OTLP_HEADERS`）、重试分类及 OTLP `partialSuccess` 响应解析

## 安装

```toml
[dependencies]
"lin-community/otel" = "0.2.3"
```

要求 Lin `>=0.22.0-rc.1`。依赖：`lin-community/tls >=0.5.0`。

```bash
lin fetch
```

## 使用示例

### W3C Trace Context 传播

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

### Tracing、Metrics 与 OTLP/HTTP 导出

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

	// OTLP/HTTP JSON 导出（例如监听在 :4318 的 OpenTelemetry Collector）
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

## 测试

默认测试 100% 离线运行，包含回环 HTTP OTLP 服务端测试：

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
```

运行编码器、tracing/metrics 导出器与回环 HTTP 传输基准测试：

```bash
lin bench . --samples 5 --time 200ms
```

### 基准测试（`Lin 0.22.0-rc.1`，Apple M6 `aarch64-macos`，`samples=5, time=200ms`）

| 基准项 | `0.2.2` 基线 | `0.2.3` | 加速比 | 每次分配（`0.2.2` → `0.2.3`） |
| --- | ---: | ---: | ---: | --- |
| `BenchBatchQueueDrainLargeInto`（复用 `DrainBatchInto`） | `481.0 us` | **`8.8 us`** | **54.66x** | `1.1 MB / 182` → **`0 B / 0`** |
| `BenchParseOtlpPartialSuccess` | `2.3 us` | **`248.6 ns`** | **9.25x** | `1.5 KB / 8` → **`0 B / 0`** |
| `BenchTraceparentParseAndFormatInto`（复用 `FormatTraceparentInto`） | `590.8 ns` | **`197.3 ns`** | **2.99x** | `112 B / 2` → **`0 B / 0`** |
| `BenchTraceparentParseAndFormat` | `590.8 ns` | **`252.2 ns`** | **2.34x** | `112 B / 2` → **`65 B / 1`** |
| `BenchBuildOtlpHttpRequestBytesInto`（复用 `List[U8]`） | `886.3 ns` | **`478.7 ns`** | **1.85x** | `496 B / 3` → **`0 B / 0`** |
| `BenchEncodeTracesJsonSmallBatchToBuilder`（32 spans，复用 `StringBuilder`） | `38.5 us` | **`23.7 us`** | **1.62x** | `32.2 KB / 29` → **`0 B / 0`** |
| `BenchEncodeTracesJsonLargeBatchToBuilder`（256 spans，复用 `StringBuilder`） | `136.6 us` | **`87.0 us`** | **1.57x** | `114.2 KB / 29` → **`0 B / 0`** |
| `BenchEncodeTracesJsonSmallBatch`（32 spans） | `38.5 us` | **`25.2 us`** | **1.53x** | `32.2 KB / 29` → **`15.3 KB / 2`** |
| `BenchEncodeTracesJsonLargeBatch`（256 spans） | `136.6 us` | **`91.0 us`** | **1.50x** | `114.2 KB / 29` → **`66.3 KB / 2`** |
| `BenchEncodeMetricsJsonToBuilder`（复用 `StringBuilder`） | `3.6 us` | **`2.4 us`** | **1.50x** | `2.1 KB / 9` → **`0 B / 0`** |
| `BenchFormatOtlpHttp11Head` | `745.6 ns` | **`523.7 ns`** | **1.42x** | `305 B / 4` → **`256 B / 1`** |
| `BenchBatchQueueDrainLarge`（2048 spans / 64 每批） | `481.0 us` | **`352.6 us`** | **1.36x** | `1.1 MB / 182` → **`771.2 KB / 101`** |
| `BenchEncodeMetricsJson` | `3.6 us` | **`2.7 us`** | **1.33x** | `2.1 KB / 9` → **`1.0 KB / 2`** |
| `BenchBuildOtlpHttpRequestBytes` | `886.3 ns` | **`731.7 ns`** | **1.21x** | `496 B / 3` → **`368 B / 2`** |
| `BenchLoopbackHttpOtlpExport`（16 spans TCP 回环） | `96.9 us` | **`86.6 us`** | **1.12x** | `47.6 KB / 72` → **`41.5 KB / 40`** |

也可针对本地 OTLP/HTTP Collector（例如监听 `:14318` 的 `otel/opentelemetry-collector`）执行实时集成测试：

```bash
LIN_OTEL_TEST_ENDPOINT=http://127.0.0.1:14318 lin test --no-cache
```

## 行为说明

- **采样**：当提供有效的远端/本地父 `SpanContext` 时，`Sampler.ShouldSample` 基于父级决策；否则应用配置的 `AlwaysOn` / `AlwaysOff` / `TraceIdRatio` 策略。
- **关闭与刷新**：`TracerProvider.Shutdown()` 会丢弃待发送 span（计入 `DroppedCount()`）、拒绝后续 span，并使 `FlushWith`/`FlushTraces` 成为返回 `0` 的空操作。导出失败的批次会重新入队，避免数据丢失。
- **HTTP 请求头**：包含 CR/LF 的请求头名称或值会被拒绝并返回 `InvalidConfig`（请求头注入防护）。
- **HTTPS 传输**：基于 `lin-community/tls` 的纯 Lin TLS 1.3 实现（无子进程、无临时文件、无 shell）。始终启用证书链与主机名校验；可通过 `WithRootCaPem()`/`WithCaPem()` 提供自定义 CA PEM 证书包。`OtlpExporterConfig.rootCaPem` 默认为 `""`（使用系统根证书库），字面量构造结构体时可省略。当 `timeoutMs <= 0` 时默认超时为 10s。HTTP 与 HTTPS 共用相同的字节缓冲响应读取器；IPv6 字面量在 URL、`Host` 请求头与 origin 键中均使用方括号包裹。
- **重定向与限制**：`http://` 与 `https://` 请求仅跟随 `301`、`302`、`307` 与 `308` 重定向（最多 5 跳），支持相对/绝对 `Location` 解析与环检测，并保留 POST 方法与载荷。`300`、`303`、`304`、`305` 及其他 3xx 响应视作非成功响应并返回 `HttpStatus` 错误，不会发起后续请求；特意不跟随 `303 See Other`，防止 OTLP POST 请求体被重放为 `GET`。发生任何 scheme/host/port 变更时均剥离 `Authorization`、`Proxy-Authorization`（大小写不敏感匹配）、`Cookie` 与 `Host`，保留安全请求头与 POST 载荷。响应头限制为 64 KiB，响应体限制为 1 MiB；可跟随的重定向响应体不会被缓冲。
- **环境变量**：`OtlpExporterConfig.FromEnv()` 支持 `OTEL_EXPORTER_OTLP_ENDPOINT`（含 `http://[::1]:4318`）、`OTEL_EXPORTER_OTLP_HEADERS`（值经过 URL 解码）与 `OTEL_EXPORTER_OTLP_TIMEOUT`（毫秒）。
- **指标冲突与基数上限**：以不同仪表类型注册同名指标会被记录在 `Meter.Conflicts()` / `ConflictCount()` 中；每种仪表类型使用带类型消歧的独立键注册，确保两个仪表的序列仍可无损采集。每个仪表的序列上限为 `MAX_SERIES_PER_INSTRUMENT`（2000），溢出部分计入 `DroppedSeries()`。
- **随机性**：若操作系统 CSPRNG 不可用，ID 生成将回退到 `std.rand.Rng` 并递增 `RandomFallbackCount()` 以便观测。提供方钩子 `SecureRandomBytesWith` 为公开接口，调用方可注入或观测自定义熵源。

## 许可证

Apache-2.0
