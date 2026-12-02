# Collector RC adapter

This module adapts the public Agent RC engine to the SDK-facing RC protocol and component lifecycle. The Datadog extension registers its handler on the shared `pkg/datadog/sdk` listener; the SDK listener does not depend on the RC engine.

The engine uses public snapshot `v0.84.0-devel.0.20261030015547-4fcf7d423463`, matching the Agent commit already used by contrib dependencies. No unmerged Agent changes, companion Agent or copied coordinator are required. The engine retains shared polling, signed configuration verification, caching, targeting and SDK response generation. Collector 0.164 / stable 1.70 is the tested minimum API; component tests also exercise the current version.

## Published-engine POC limits

The engine owns its backend HTTP client. Basic proxy settings pass through the extension's Agent configuration bridge and normal HTTPS verification remains enabled. Collector custom CA/mTLS settings and HTTP instrumentation do not apply to that RC client. `request_timeout` bounds SDK-facing requests, not background backend calls, which lack adapter-imposed total deadlines, shutdown cancellation and explicit idle-pool cleanup. The client follows Go's default redirect policy; a stalled backend can delay updates and shutdown.

Use the fixed Datadog backend and system-trusted TLS for this POC. The engine rejects `tls.insecure_skip_verify`; the extension's insecure proxy example cannot be used with RC. Forwarding-only HTTP restrictions do not apply to an RC-only listener, but settings such as custom headers and authentication are not passed to the engine.

RC startup requires an explicit Agent compatibility version in the build, using the linker option `-X github.com/DataDog/datadog-agent/pkg/version.AgentVersion=<compatible-version>`. The adapter rejects empty, invalid and placeholder versions, including the dependency's default `6.0.0`, instead of silently advertising RC with that identity. The same compatibility version is sent to the backend and returned by `/info`; it is not the Collector release version. This build flag remains experimental scaffolding, not a final Collector identity contract.

The extension supplies its resolved hostname to RC. Per-SDK container tags are not enriched, so container-tag targeting is not supported; service, environment and version targeting remain available. Standalone Collector identity and backend health reporting, production transport/lifecycle behavior and broader compatibility still need agreement. SDK instrumentation telemetry forwarding and DI delivery retain their independent HTTP controls; OpAMP and direct OTLP DI intake are future work.

## Configuration

The shared listener is configured only through the extension's `sdk_http` and optional `sdk_endpoint` override. `remote_config` accepts `enabled`, `cache_directory`, `refresh_interval` and `request_timeout`; listener settings nested under it are rejected. The shared listener's body limit also applies to RC requests.

`refresh_interval` defaults to zero, which leaves polling under the engine's backend-directed defaults. Explicit overrides must be at least five seconds. The listener's outer deadline leaves one second beyond `request_timeout` for the handler to return an HTTP 504; it still returns HTTP 503 if the handler does not finish. This does not make the published engine's background requests cancellable.
