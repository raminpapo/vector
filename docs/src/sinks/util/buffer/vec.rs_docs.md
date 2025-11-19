# Documentation: src/sinks/util/buffer/vec.rs

## File Metadata
- **Path**: `src/sinks/util/buffer/vec.rs`
- **Type**: .rs
- **Size**: 4,116 characters, 144 lines
- **Words**: ~315 words

## Original Source

```rust
use bytes::Bytes;

use super::{Batch, BatchSize, PushResult, err_event_too_large};

pub trait EncodedLength {
    fn encoded_length(&self) -> usize;
}

/// Note: This has been deprecated, please do not use when creating new Sinks.
#[derive(Clone)]
pub struct VecBuffer<T> {
    batch: Option<Vec<T>>,
    bytes: usize,
    settings: BatchSize<Self>,
}

impl<T> VecBuffer<T> {
    pub const fn new(settings: BatchSize<Self>) -> Self {
        Self::new_with_settings(settings)
    }

    const fn new_with_settings(settings: BatchSize<Self>) -> Self {
        Self {
            batch: None,
            bytes: 0,
            settings,
        }
    }
}

impl<T: EncodedLength> Batch for VecBuffer<T> {
    type Input = T;
    type Output = Vec<T>;

    fn push(&mut self, item: Self::Input) -> PushResult<Self::Input> {
        let new_bytes = self.bytes + item.encoded_length();
        if self.is_empty() && item.encoded_length() > self.settings.bytes {
            err_event_too_large(item.encoded_length(), self.settings.bytes)
        } else if self.num_items() >= self.settings.events || new_bytes > self.settings.bytes {
            PushResult::Overflow(item)
        } else {
            let events = self.settings.events;
            let batch = self.batch.get_or_insert_with(|| Vec::with_capacity(events));
            batch.push(item);
            self.bytes = new_bytes;
            PushResult::Ok(batch.len() >= self.settings.events || new_bytes >= self.settings.bytes)
        }
    }

    fn is_empty(&self) -> bool {
        self.batch.as_ref().map(Vec::is_empty).unwrap_or(true)
    }

    fn fresh(&self) -> Self {
        Self::new_with_settings(self.settings)
    }

    fn finish(self) -> Self::Output {
        self.batch.unwrap_or_default()
    }

    fn num_items(&self) -> usize {
        self.batch.as_ref().map(Vec::len).unwrap_or(0)
    }
}

impl EncodedLength for Bytes {
    fn encoded_length(&self) -> usize {
        self.len()
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use crate::sinks::util::BatchSettings;

    impl EncodedLength for String {
        fn encoded_length(&self) -> usize {
            self.len() + 1
        }
    }

    #[test]
    fn obeys_max_events() {
        let mut batch_settings = BatchSettings::default();
        batch_settings.size.events = 2;

        let mut buffer = VecBuffer::new(batch_settings.size);
        let data = "dummy".to_string();

        assert!(buffer.is_empty());
        assert_eq!(buffer.num_items(), 0);

        assert_eq!(buffer.push(data.clone()), PushResult::Ok(false));
        assert!(!buffer.is_empty());
        assert_eq!(buffer.num_items(), 1);

        assert_eq!(buffer.push(data.clone()), PushResult::Ok(true));
        assert!(!buffer.is_empty());
        assert_eq!(buffer.num_items(), 2);

        assert_eq!(buffer.push(data.clone()), PushResult::Overflow(data));
        assert!(!buffer.is_empty());
        assert_eq!(buffer.num_items(), 2);

        assert_eq!(buffer.finish().len(), 2);
    }

    #[test]
    fn obeys_max_bytes() {
        let mut batch_settings = BatchSettings::default();
        batch_settings.size.bytes = 22;
        batch_settings.size.events = 99;

        let mut buffer = VecBuffer::new(batch_settings.size);
        let data = "some bytes".to_string();

        assert!(buffer.is_empty());
        assert_eq!(buffer.num_items(), 0);

        assert_eq!(
            buffer.push("this record is just too long to be inserted".into()),
            PushResult::Ok(false)
        );
        assert!(buffer.is_empty());
        assert_eq!(buffer.num_items(), 0);

        assert_eq!(buffer.push(data.clone()), PushResult::Ok(false));
        assert!(!buffer.is_empty());
        assert_eq!(buffer.num_items(), 1);

        assert_eq!(buffer.push(data.clone()), PushResult::Ok(true));
        assert!(!buffer.is_empty());
        assert_eq!(buffer.num_items(), 2);

        assert_eq!(buffer.push(data.clone()), PushResult::Overflow(data));
        assert!(!buffer.is_empty());
        assert_eq!(buffer.num_items(), 2);

        assert_eq!(buffer.finish().len(), 2);
    }
}

```

## High-Level Overview

**File Purpose** (from header comments):
Note: This has been deprecated, please do not use when creating new Sinks.
[derive(Clone)]

**Rust Source File**

- Contains 1 struct definition(s)
- Contains 1 trait definition(s)
- Contains 2 implementation block(s)
- Contains 12 function(s)
- Contains 2 test(s)
- Uses derive macros

## Detailed Walkthrough

- **EncodedLength** (trait): Public trait
- **VecBuffer** (struct): Public struct
- **fn** (const): Public const

## Code Structure

**Imports/Dependencies**: 2 import statements
**Modules**: tests

## Dependencies and Related Files

- Module: `sinks::util::BatchSettings`

## Usage Examples

**Tests found**: 2 test functions
- `obeys_max_events`
- `obeys_max_bytes`

## Performance & Security Notes

**Performance**: Uses cloning operations - verify necessity
**Performance**: Uses heap-allocated collections

## Testing

**Test Coverage**: Contains 2 unit test(s)

To run tests:
```bash
cargo test
```

---
*Generated by Repo Book Generator on 2025-11-19T02:19:47.017719*
