# Documentation: src/transforms/trace_to_log.rs

## File Metadata
- **Path**: `src/transforms/trace_to_log.rs`
- **Type**: .rs
- **Size**: 4,064 characters, 136 lines
- **Words**: ~344 words

## Original Source

```rust
use vector_lib::config::{LogNamespace, clone_input_definitions};
use vector_lib::configurable::configurable_component;

use crate::config::OutputId;
use crate::{
    config::{DataType, GenerateConfig, Input, TransformConfig, TransformContext, TransformOutput},
    event::{Event, LogEvent},
    schema::Definition,
    transforms::{FunctionTransform, OutputBuffer, Transform},
};

/// Configuration for the `trace_to_log` transform.
///
/// This is a naive implementation that simply converts a `TraceEvent` to a `LogEvent`.
/// The conversion preserves all trace attributes (span IDs, trace IDs, etc.) as log fields without modification.
/// This will need to be updated when Vector's trace data model is finalized to properly handle trace-specific semantics and field mappings.
#[configurable_component(transform("trace_to_log", "Convert trace events to log events."))]
#[derive(Clone, Debug, Default)]
#[serde(deny_unknown_fields)]
pub struct TraceToLogConfig {
    /// The namespace to use for logs. This overrides the global setting.
    #[serde(default)]
    #[configurable(metadata(docs::hidden))]
    pub log_namespace: Option<bool>,
}

impl GenerateConfig for TraceToLogConfig {
    fn generate_config() -> toml::Value {
        toml::Value::try_from(Self {
            log_namespace: None,
        })
        .unwrap()
    }
}

#[async_trait::async_trait]
#[typetag::serde(name = "trace_to_log")]
impl TransformConfig for TraceToLogConfig {
    async fn build(&self, _context: &TransformContext) -> crate::Result<Transform> {
        Ok(Transform::function(TraceToLog))
    }

    fn enable_concurrency(&self) -> bool {
        true
    }

    fn input(&self) -> Input {
        Input::trace()
    }

    fn outputs(
        &self,
        _: vector_lib::enrichment::TableRegistry,
        input_definitions: &[(OutputId, Definition)],
        _: LogNamespace,
    ) -> Vec<TransformOutput> {
        vec![TransformOutput::new(
            DataType::Log,
            clone_input_definitions(input_definitions),
        )]
    }
}

#[derive(Clone, Debug)]
pub struct TraceToLog;

impl FunctionTransform for TraceToLog {
    fn transform(&mut self, output: &mut OutputBuffer, event: Event) {
        if let Event::Trace(trace) = event {
            output.push(Event::Log(LogEvent::from(trace)));
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use crate::test_util::components::assert_transform_compliance;
    use crate::transforms::test::create_topology;
    use tokio::sync::mpsc;
    use tokio_stream::wrappers::ReceiverStream;
    use vector_lib::event::TraceEvent;

    #[test]
    fn generate_config() {
        crate::test_util::test_generate_config::<TraceToLogConfig>();
    }

    async fn do_transform(trace: TraceEvent) -> Option<LogEvent> {
        assert_transform_compliance(async move {
            let config = TraceToLogConfig {
                log_namespace: Some(false),
            };
            let (tx, rx) = mpsc::channel(1);
            let (topology, mut out) = create_topology(ReceiverStream::new(rx), config).await;

            tx.send(trace.into()).await.unwrap();

            let result = out.recv().await;

            drop(tx);
            topology.stop().await;
            assert_eq!(out.recv().await, None);

            result
        })
        .await
        .map(|e| e.into_log())
    }

    #[tokio::test]
    async fn transform_trace() {
        use vrl::btreemap;

        let trace = TraceEvent::from(btreemap! {
            "span_id" => "abc123",
            "trace_id" => "xyz789",
            "span_name" => "test-span",
            "service" => "my-service",
        });

        let (expected_map, _) = trace.clone().into_parts();

        let log = do_transform(trace).await.unwrap();
        let (actual_value, _) = log.into_parts();
        let actual_map = actual_value
            .into_object()
            .expect("log value should be an object");

        assert_eq!(
            actual_map, expected_map,
            "Trace data fields should be preserved"
        );
    }
}

```

## High-Level Overview

**File Purpose** (from header comments):
Configuration for the `trace_to_log` transform.

This is a naive implementation that simply converts a `TraceEvent` to a `LogEvent`.
The conversion preserves all trace attributes (span IDs, trace IDs, etc.) as log fields without modification.
This will need to be updated when Vector's trace data model is finalized to properly handle trace-specific semantics and field mappings.
[configurable_component(transform("trace_to_log", "Convert trace events to log events."))]
[derive(Clone, Debug, Default)]
[serde(deny_unknown_fields)]

**Rust Source File**

- Contains 2 struct definition(s)
- Contains 3 implementation block(s)
- Contains 9 function(s)
- Contains 1 test(s)
- Uses async/await
- Async runtime dependencies detected
- Uses derive macros

## Detailed Walkthrough

- **TraceToLogConfig** (struct): Public struct
- **TraceToLog** (struct): Public struct

## Code Structure

**Imports/Dependencies**: 4 import statements
**Modules**: tests

## Dependencies and Related Files

- Module: `config::OutputId`
- Module: `test_util::components::assert_transform_compliance`
- Module: `transforms::test::create_topology`

## Usage Examples

**Tests found**: 1 test functions
- `generate_config`

## Performance & Security Notes

**Performance**: Uses cloning operations - verify necessity
**Performance**: Async operations - requires async runtime
**Performance**: Uses heap-allocated collections

## Testing

**Test Coverage**: Contains 1 unit test(s)

To run tests:
```bash
cargo test
```

---
*Generated by Repo Book Generator on 2025-11-19T02:19:46.115826*
