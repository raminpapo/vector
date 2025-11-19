# Documentation: src/test_util/mock/sources/basic.rs

## File Metadata
- **Path**: `src/test_util/mock/sources/basic.rs`
- **Type**: .rs
- **Size**: 4,456 characters, 155 lines
- **Words**: ~323 words

## Original Source

```rust
use std::{
    num::NonZeroUsize,
    sync::{
        Arc, Mutex,
        atomic::{AtomicUsize, Ordering},
    },
};

use async_trait::async_trait;
use vector_lib::{
    buffers::{
        config::MemoryBufferSize,
        topology::channel::{LimitedReceiver, limited},
    },
    config::{DataType, LogNamespace, SourceOutput},
    configurable::configurable_component,
    event::EventContainer,
    schema::Definition,
    source::Source,
    source_sender::SourceSenderItem,
};

use crate::config::{SourceConfig, SourceContext};

/// Configuration for the `test_basic` source.
#[configurable_component(source("test_basic", "Test (basic)."))]
#[derive(Clone, Debug)]
#[serde(default)]
pub struct BasicSourceConfig {
    #[serde(skip)]
    receiver: Arc<Mutex<Option<LimitedReceiver<SourceSenderItem>>>>,

    #[serde(skip)]
    event_counter: Option<Arc<AtomicUsize>>,

    #[serde(skip)]
    data_type: Option<DataType>,

    #[serde(skip)]
    force_shutdown: bool,

    /// Meaningless field that only exists for triggering config diffs during topology reloading.
    data: Option<String>,
}

impl Default for BasicSourceConfig {
    fn default() -> Self {
        let (_, receiver) = limited(MemoryBufferSize::MaxEvents(
            NonZeroUsize::new(1000).unwrap(),
        ));
        Self {
            receiver: Arc::new(Mutex::new(Some(receiver))),
            event_counter: None,
            data_type: Some(DataType::all_bits()),
            force_shutdown: false,
            data: None,
        }
    }
}

impl_generate_config_from_default!(BasicSourceConfig);

impl BasicSourceConfig {
    pub fn new(receiver: LimitedReceiver<SourceSenderItem>) -> Self {
        Self {
            receiver: Arc::new(Mutex::new(Some(receiver))),
            event_counter: None,
            data_type: Some(DataType::all_bits()),
            force_shutdown: false,
            data: None,
        }
    }

    pub fn new_with_data(receiver: LimitedReceiver<SourceSenderItem>, data: &str) -> Self {
        Self {
            receiver: Arc::new(Mutex::new(Some(receiver))),
            event_counter: None,
            data_type: Some(DataType::all_bits()),
            force_shutdown: false,
            data: Some(data.into()),
        }
    }

    pub fn new_with_event_counter(
        receiver: LimitedReceiver<SourceSenderItem>,
        event_counter: Arc<AtomicUsize>,
    ) -> Self {
        Self {
            receiver: Arc::new(Mutex::new(Some(receiver))),
            event_counter: Some(event_counter),
            data_type: Some(DataType::all_bits()),
            force_shutdown: false,
            data: None,
        }
    }

    pub fn set_force_shutdown(&mut self, force_shutdown: bool) {
        self.force_shutdown = force_shutdown;
    }
}

#[async_trait]
#[typetag::serde(name = "test_basic")]
impl SourceConfig for BasicSourceConfig {
    async fn build(&self, cx: SourceContext) -> crate::Result<Source> {
        let wrapped = Arc::clone(&self.receiver);
        let event_counter = self.event_counter.clone();
        let mut recv = wrapped.lock().unwrap().take().unwrap();
        let shutdown1 = cx.shutdown.clone();
        let shutdown2 = cx.shutdown;
        let mut out = cx.out;
        let force_shutdown = self.force_shutdown;

        Ok(Box::pin(async move {
            tokio::pin!(shutdown1);
            tokio::pin!(shutdown2);

            loop {
                tokio::select! {
                    biased;

                    _ = &mut shutdown1, if force_shutdown => break,

                    Some(array) = recv.next() => {
                        if let Some(counter) = &event_counter {
                            counter.fetch_add(array.len(), Ordering::Relaxed);
                        }

                        if let Err(e) = out.send_event(array).await {
                            error!(message = "Error sending in sink..", %e);
                            return Err(())
                        }
                    },

                    _ = &mut shutdown2, if !force_shutdown => break,
                }
            }

            info!("Finished sending.");
            Ok(())
        }))
    }

    fn outputs(&self, _global_log_namespace: LogNamespace) -> Vec<SourceOutput> {
        vec![SourceOutput::new_maybe_logs(
            self.data_type.unwrap(),
            Definition::default_legacy_namespace(),
        )]
    }

    fn can_acknowledge(&self) -> bool {
        false
    }
}

```

## High-Level Overview

**File Purpose** (from header comments):
Configuration for the `test_basic` source.
[configurable_component(source("test_basic", "Test (basic)."))]
[derive(Clone, Debug)]
[serde(default)]

**Rust Source File**

- Contains 1 struct definition(s)
- Contains 3 implementation block(s)
- Contains 8 function(s)
- Uses async/await
- Async runtime dependencies detected
- Uses derive macros

## Detailed Walkthrough

- **BasicSourceConfig** (struct): Public struct
- **new** (fn): Public fn
- **new_with_data** (fn): Public fn
- **new_with_event_counter** (fn): Public fn
- **set_force_shutdown** (fn): Public fn

## Code Structure

**Imports/Dependencies**: 4 import statements

## Dependencies and Related Files

- Module: `config::`

## Usage Examples

No usage examples found in file.

## Performance & Security Notes

**Performance**: Uses cloning operations - verify necessity
**Performance**: Async operations - requires async runtime
**Performance**: Uses heap-allocated collections

## Testing

No test information available.

---
*Generated by Repo Book Generator on 2025-11-19T02:19:48.575563*
