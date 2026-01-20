# OpenTelemetry Certified Associate (OTCA) Study Guide

## Exam Overview

| Detail | Information |
|--------|-------------|
| **Provider** | Linux Foundation |
| **Format** | Multiple-choice questions |
| **Prerequisites** | None |
| **Focus** | Concepts, component relationships, and how things work (not deep configuration details) |

---

## Exam Domains & Weights

| Domain | Weight |
|--------|--------|
| Fundamentals of Observability | 18% |
| The OpenTelemetry API and SDK | **46%** |
| The OpenTelemetry Collector | 26% |
| Maintaining and Debugging Observability Pipelines | 10% |

---

# Domain 1: Fundamentals of Observability (18%)

## 1.1 Telemetry Data

### The Three Pillars of Observability
- **Traces**: Record the path of a request through distributed systems
- **Metrics**: Numerical measurements collected over time (counters, gauges, histograms)
- **Logs**: Timestamped text records of discrete events

### Why OpenTelemetry?
- **Vendor Neutrality**: Avoid vendor lock-in
- **Standardization**: Unified approach to telemetry data collection
- **Interoperability**: Works with multiple backends (Jaeger, Prometheus, Zipkin, etc.)

### Monitoring vs. Observability
- **Monitoring**: Knowing *what* is happening (predefined dashboards, alerts)
- **Observability**: Understanding *why* it's happening (ability to ask arbitrary questions)

### Signal Maturity Status
| Signal | Status |
|--------|--------|
| Tracing | **Stable** |
| Metrics | **Stable** |
| Logs | **Stable** (as of 2024) |
| Profiling | Development (accepted 2024) |

**Study Resources:**
- https://opentelemetry.io/docs/what-is-opentelemetry/
- https://opentelemetry.io/status/

---

## 1.2 Semantic Conventions

Standardized naming for attributes to ensure consistency across systems.

### Resource Attributes (Immutable - describes "what" produces telemetry)
- `service.name`
- `service.version`
- `k8s.pod.name`
- `cloud.region`
- `host.id`

### Span Attributes (Dynamic - describes "what action" is happening)
**HTTP:**
- `http.request.method` (GET, POST)
- `http.response.status_code` (200, 500)
- `http.route` (/api/v1/users)

**Database:**
- `db.system` (mysql, postgresql)
- `db.statement` (SELECT * FROM users)

> **Note:** Semantic conventions evolve. Older conventions like `http.method` are migrating to `http.request.method`.

**Study Resources:**
- https://opentelemetry.io/docs/concepts/semantic-conventions/
- https://opentelemetry.io/docs/specs/semconv/

---

## 1.3 Instrumentation

### Automatic (Zero-Code) Instrumentation
- Uses agents or SDKs to collect data without code changes
- Quick to implement
- Limited customization

### Manual Instrumentation
- Uses OpenTelemetry API/SDK to define custom spans and metrics
- Full control over what's captured
- Requires code changes

**Study Resources:**
- https://opentelemetry.io/docs/concepts/instrumentation/

---

## 1.4 Analysis and Outcomes

Understanding how telemetry data enables:
- Root cause analysis
- Performance optimization
- Capacity planning
- SLA monitoring

---

# Domain 2: The OpenTelemetry API and SDK (46%)

**This is the largest domain - focus heavily here!**

## 2.1 API vs SDK Distinction

| Aspect | API | SDK |
|--------|-----|-----|
| **Purpose** | Defines interfaces for instrumentation | Implements the API |
| **Users** | Library authors | Application owners |
| **Dependencies** | Zero dependencies, safe to include | Has dependencies |
| **Role** | Creating spans, metrics | Configuration, processing, export |

> **Key Point:** Libraries should ONLY depend on API. Applications configure the SDK at startup.

---

## 2.2 Data Models

### Traces Data Model
- **Trace**: A complete request path through the system
- **Span**: A single unit of work within a trace
  - `trace_id`: Unique identifier for the entire trace
  - `span_id`: Unique identifier for this span
  - `parent_span_id`: Links to parent span
  - Span Events: Timestamped annotations
  - Span Attributes: Key-value metadata

### Metrics Data Model

**Synchronous Instruments (called when event occurs):**
| Instrument | Description | Example |
|------------|-------------|---------|
| `Counter` | Only increases (monotonic) | `http_requests_total` |
| `UpDownCounter` | Increases or decreases | `queue_size` |
| `Histogram` | Records value distribution | `http_response_time` |

**Asynchronous Instruments (observed periodically):**
| Instrument | Description | Example |
|------------|-------------|---------|
| `ObservableCounter` | Async monotonic counter | Total CPU time |
| `ObservableUpDownCounter` | Async up/down counter | Memory usage |
| `ObservableGauge` | Async point-in-time value | Current temperature |

> **Note:** OTel does NOT have `Summary` type (that's Prometheus-specific). Use `Histogram` instead.

### Logs Data Model
- Bridges legacy logging systems
- Log records contain: timestamp, severity, body, attributes, trace context

**Study Resources:**
- https://opentelemetry.io/docs/specs/otel/metrics/data-model/
- https://opentelemetry.io/docs/specs/otel/logs/data-model/

---

## 2.3 Context Propagation

**Critical concept - the "glue" of distributed tracing!**

### How It Works
Context propagation transfers metadata (Trace ID, Span ID) between services to connect spans into a complete trace.

```
Request to service A  
├─ Span A (trace_id: 123, span_id: A1, parent: null)  
   ├─ Span B - call service B (trace_id: 123, span_id: B1, parent: A1)  
   │  └─ Span C - query DB (trace_id: 123, span_id: C1, parent: B1)  
   └─ Span D - call service C (trace_id: 123, span_id: D1, parent: A1)
```

### W3C Trace Context (traceparent header)
```
Format: version-traceid-parentid-traceflags
Example: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

### Baggage
- Custom key-value pairs transmitted across services
- Does NOT create new spans
- Used for filtering or sampling (e.g., `userid=123`, `env=prod`)

### Propagators
Objects responsible for:
- **Injecting**: Attaching context to outgoing requests
- **Extracting**: Retrieving context from incoming requests

**Study Resources:**
- https://opentelemetry.io/docs/concepts/context-propagation/
- https://www.w3.org/TR/trace-context/

---

## 2.4 SDK Pipelines

### TracerProvider Flow
`TracerProvider` → `Tracer` → `Spans` → `SpanProcessor` → `SpanExporter` → Backend

### MeterProvider Flow
`MeterProvider` → `Meter` → `Instruments` → `MetricReader` → `MetricExporter` → Backend

### Span Processors

| Processor | Behavior | Use Case |
|-----------|----------|----------|
| `SimpleSpanProcessor` | Sends immediately (1:1) | **Development/debugging ONLY** |
| `BatchSpanProcessor` | Batches spans, sends periodically | **Production (mandatory)** |

> **Warning:** Using `SimpleSpanProcessor` in production will severely slow down your application!

### Exporters
- Send data to backends (OTLP, Jaeger, Zipkin, Console)
- Configure appropriate timeouts to avoid hanging

**Study Resources:**
- https://opentelemetry.io/docs/specs/otel/trace/sdk/#span-processor

---

## 2.5 Configuration

### Environment Variables
Common configuration via environment variables:
- `OTEL_SERVICE_NAME`
- `OTEL_EXPORTER_OTLP_ENDPOINT`
- `OTEL_TRACES_SAMPLER`
- `OTEL_RESOURCE_ATTRIBUTES`

### OTLP (OpenTelemetry Protocol)
The unified protocol for delivering telemetry data to backends.

**Study Resources:**
- https://opentelemetry.io/docs/zero-code/net/configuration/

---

## 2.6 Sampling Strategies

### Head Sampling (at SDK/Client)
Decided immediately when trace starts.

| Strategy | Description |
|----------|-------------|
| `AlwaysOn` | Sample everything |
| `AlwaysOff` | Sample nothing |
| `TraceIDRatioBased` | Sample a percentage |
| `ParentBased` | Follow parent's decision |

**Pros:** Saves the most resources (dropped traces not processed)
**Cons:** May miss critical error traces (errors unknown at start)

### Tail Sampling (at Collector)
Decided after trace is complete.

**Pros:** Keep exactly the interesting traces (high latency, errors)
**Cons:** Consumes RAM/CPU at Collector (must store spans temporarily)

**Study Resources:**
- https://opentelemetry.io/docs/concepts/sampling/

---

## 2.7 Agents

- Zero-code instrumentation approach
- Runs alongside application
- Automatically instruments common libraries/frameworks

**Study Resources:**
- https://opentelemetry.io/docs/collector/deployment/agent/

---

# Domain 3: The OpenTelemetry Collector (26%)

## 3.1 Architecture Overview

The Collector is the "heart" of OTel architecture with a pipeline structure:

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  Receivers  │ -> │ Processors  │ -> │  Exporters  │
│ (ingestion) │    │(transform)  │    │(destination)│
└─────────────┘    └─────────────┘    └─────────────┘
```

### Components

**Receivers** - Ingest data into the Collector
- `otlp`: OTLP protocol (gRPC/HTTP)
- `jaeger`: Jaeger format
- `prometheus`: Prometheus scrape
- `zipkin`: Zipkin format

**Processors** - Transform/filter data
- `batch`: Batches data for efficiency
- `memory_limiter`: Prevents OOM crashes
- `attributes`: Add/modify/delete attributes
- `filter`: Drop unwanted telemetry
- `transform`: OTTL-based transformations

**Exporters** - Send data to backends
- `otlp`: OTLP protocol
- `prometheus`: Prometheus remote write
- `jaeger`: Jaeger backend
- `debug`: Console output (for debugging)

**Extensions** - Auxiliary components (don't process telemetry)
- `health_check`: Liveness/readiness probes
- `pprof`: CPU/RAM profiling
- `zpages`: Real-time status web interface

---

## 3.2 Configuration

### YAML Structure
```yaml
extensions:
  health_check:

receivers:
  otlp:
    protocols:
      grpc:
      http:

processors:
  batch:
  memory_limiter:
    limit_mib: 512

exporters:
  otlp:
    endpoint: "backend:4317"
  debug:

service:
  extensions: [health_check]
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp, debug]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp]
    logs:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp]
```

> **Important:** `memory_limiter` should be the FIRST processor in the pipeline!

**Study Resources:**
- https://opentelemetry.io/docs/collector/configuration/
- https://opentelemetry.io/docs/security/config-best-practices/

---

## 3.3 Deployment Patterns

### Agent Mode (Sidecar/DaemonSet)
- Runs next to the application (same Pod or Node)
- Receives data from app → adds metadata → sends to Gateway
- Reduces connection management load for app

### Gateway Mode (Standalone Service)
- Independent Collector cluster (Deployment)
- Receives from Agents → heavy processing → sends to Backend
- Handles: Tail Sampling, Batching, Filtering, Credential management

### No Collector (Direct)
- App sends directly to backend
- Rarely used in production (lacks flexibility)

```
┌─────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────┐
│   App   │ --> │Agent Collector│ --> │Gateway Collector│ --> │ Backend │
└─────────┘     └─────────────┘     └─────────────┘     └─────────┘
```

**Study Resources:**
- https://opentelemetry.io/docs/collector/deployment/
- https://opentelemetry.io/docs/collector/installation/

---

## 3.4 Scaling

### Load Balancing
- Multiple Gateway replicas behind a Load Balancer
- Distributes trace load across collectors

### Trace ID Awareness (Critical for Tail Sampling!)
- All spans of the same Trace ID **must** arrive at the same Collector instance
- Use **Load Balancing Exporter** with hash ring (based on TraceID)

**Study Resources:**
- https://opentelemetry.io/docs/collector/scaling/

---

## 3.5 Transforming Data

### Transform Processor (OTTL)
OpenTelemetry Transformation Language for:
- Deleting sensitive attributes: `set(attributes["password"], "****")`
- Renaming metrics
- Filtering logs

**Study Resources:**
- https://opentelemetry.io/docs/collector/transforming-telemetry/

---

# Domain 4: Maintaining and Debugging Observability Pipelines (10%)

## 4.1 Context Propagation Issues

Common problems:
- Missing trace context headers
- Incompatible propagator formats
- Broken trace chains across service boundaries

---

## 4.2 Debugging Pipelines

### Debug Exporter
- Outputs telemetry to console
- Essential for troubleshooting

### Extensions for Debugging
| Extension | Purpose |
|-----------|---------|
| `health_check` | `/health` endpoint for K8s probes |
| `pprof` | CPU/RAM profiling of Collector |
| `zpages` | Real-time status web interface |

### Self-Monitoring
- Collector exposes its own metrics (port `8888`)
- Metrics like: `otelcol_process_uptime`, `otelcol_receiver_refused_spans`

**Study Resources:**
- https://opentelemetry.io/docs/collector/troubleshooting/

---

## 4.3 Error Handling & Backpressure

### Memory Limiter Processor
- **Mandatory** - prevents Collector OOM crashes
- Place at the **beginning** of the pipeline
- Drops or refuses data when RAM threshold is hit

### Batch Processor
- Compresses and bundles data
- Reduces network request count

### Retry Mechanism
- Exporters have retry with backoff policy
- Persistent queue option available

**Study Resources:**
- https://opentelemetry.io/docs/specs/otel/error-handling/

---

## 4.4 Schema Management

### Schema URL
- Each Resource/Scope has a `schema_url`
- Points to Semantic Convention version used
- Example: `https://opentelemetry.io/schemas/1.21.0`

### Schema Transformation
- Converts data between schema versions
- Ensures compatibility with old backends/dashboards

**Study Resources:**
- https://opentelemetry.io/docs/specs/otel/schemas/

---

# Quick Reference: Key Concepts to Memorize

## OTLP
- OpenTelemetry Protocol
- Unified protocol for all telemetry types
- Supports gRPC and HTTP

## Collector Pipeline Order
`Receivers` → `Processors` → `Exporters`

## Recommended Processor Order
1. `memory_limiter` (first!)
2. `batch`
3. Other processors

## Span Processor Selection
- **Development**: `SimpleSpanProcessor`
- **Production**: `BatchSpanProcessor`

## Sampling Decision Point
- **Head Sampling**: SDK (start of trace)
- **Tail Sampling**: Collector (end of trace)

## Signal Status (2024+)
- Traces: ✅ Stable
- Metrics: ✅ Stable
- Logs: ✅ Stable
- Profiling: 🔄 Development

---

# Study Resources Summary

## Official Documentation (Primary Source)
- https://opentelemetry.io/docs/

## Key Pages to Read
1. [What is OpenTelemetry](https://opentelemetry.io/docs/what-is-opentelemetry/)
2. [Concepts - Signals](https://opentelemetry.io/docs/concepts/signals/)
3. [Context Propagation](https://opentelemetry.io/docs/concepts/context-propagation/)
4. [Semantic Conventions](https://opentelemetry.io/docs/concepts/semantic-conventions/)
5. [Collector](https://opentelemetry.io/docs/collector/)
6. [Sampling](https://opentelemetry.io/docs/concepts/sampling/)

## Practice
- Udemy OTCA Practice Exams: https://www.udemy.com/course/opentelemetry-certified-associate-otca-prep-practice-exams/

## Exam Registration
- https://training.linuxfoundation.org/certification/opentelemetry-certified-associate-otca/

---

# Study Tips

1. **Focus on the API/SDK domain (46%)** - This is nearly half the exam
2. **Understand concepts over configuration** - Exam tests understanding, not memorization of YAML
3. **Know the relationships** - How components interact with each other
4. **Practice with the official docs** - They're the primary source for exam content
5. **Understand the "why"** - Why use head vs tail sampling? Why batch processor in production?

Good luck with your OTCA exam! 🎯
