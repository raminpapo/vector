# Documentation: src/sinks/aws_s_s/request_builder.rs

## File Metadata
- **Path**: `src/sinks/aws_s_s/request_builder.rs`
- **Type**: .rs
- **Size**: 4,804 characters, 166 lines
- **Words**: ~355 words

## Original Source

```rust
use bytes::Bytes;
use vector_lib::{
    ByteSizeOf,
    request_metadata::{MetaDescriptive, RequestMetadata},
};

use crate::{
    codecs::{Encoder, EncodingConfig, Transformer},
    event::{Event, EventFinalizers, Finalizable},
    internal_events::TemplateRenderingError,
    sinks::util::{
        Compression, EncodedLength, RequestBuilder, metadata::RequestMetadataBuilder,
        request_builder::EncodeResult,
    },
    template::Template,
};

#[derive(Clone)]
pub(super) struct SSMetadata {
    pub(super) finalizers: EventFinalizers,
    pub(super) message_group_id: Option<String>,
    pub(super) message_deduplication_id: Option<String>,
}

#[derive(Clone)]
pub(super) struct SSRequestBuilder {
    encoder: (Transformer, Encoder<()>),
    message_group_id: Option<Template>,
    message_deduplication_id: Option<Template>,
}

impl SSRequestBuilder {
    pub(super) fn new(
        message_group_id: Option<Template>,
        message_deduplication_id: Option<Template>,
        encoding_config: EncodingConfig,
    ) -> crate::Result<Self> {
        let transformer = encoding_config.transformer();
        let serializer = encoding_config.build()?;
        let encoder = Encoder::<()>::new(serializer);

        Ok(Self {
            encoder: (transformer, encoder),
            message_group_id,
            message_deduplication_id,
        })
    }
}

impl RequestBuilder<Event> for SSRequestBuilder {
    type Metadata = SSMetadata;
    type Events = Event;
    type Encoder = (Transformer, Encoder<()>);
    type Payload = Bytes;
    type Request = SendMessageEntry;
    type Error = std::io::Error;

    fn compression(&self) -> Compression {
        Compression::None
    }

    fn encoder(&self) -> &Self::Encoder {
        &self.encoder
    }

    fn split_input(
        &self,
        mut event: Event,
    ) -> (Self::Metadata, RequestMetadataBuilder, Self::Events) {
        let message_group_id = match self.message_group_id {
            Some(ref tpl) => match tpl.render_string(&event) {
                Ok(value) => Some(value),
                Err(error) => {
                    emit!(TemplateRenderingError {
                        error,
                        field: Some("message_group_id"),
                        drop_event: true,
                    });
                    None
                }
            },
            None => None,
        };
        let message_deduplication_id = match self.message_deduplication_id {
            Some(ref tpl) => match tpl.render_string(&event) {
                Ok(value) => Some(value),
                Err(error) => {
                    emit!(TemplateRenderingError {
                        error,
                        field: Some("message_deduplication_id"),
                        drop_event: true,
                    });
                    None
                }
            },
            None => None,
        };

        let builder = RequestMetadataBuilder::from_event(&event);

        let metadata = SSMetadata {
            finalizers: event.take_finalizers(),
            message_group_id,
            message_deduplication_id,
        };
        (metadata, builder, event)
    }

    fn build_request(
        &self,
        client_metadata: Self::Metadata,
        metadata: RequestMetadata,
        payload: EncodeResult<Self::Payload>,
    ) -> Self::Request {
        let payload_bytes = payload.into_payload();
        let message_body = String::from(std::str::from_utf8(&payload_bytes).unwrap());

        SendMessageEntry {
            message_body,
            message_group_id: client_metadata.message_group_id,
            message_deduplication_id: client_metadata.message_deduplication_id,
            finalizers: client_metadata.finalizers,
            metadata,
        }
    }
}

#[derive(Debug, Clone)]
pub(super) struct SendMessageEntry {
    pub(super) message_body: String,
    pub(super) message_group_id: Option<String>,
    pub(super) message_deduplication_id: Option<String>,
    pub(super) finalizers: EventFinalizers,
    pub(super) metadata: RequestMetadata,
}

impl ByteSizeOf for SendMessageEntry {
    fn allocated_bytes(&self) -> usize {
        self.message_body.size_of()
            + self.message_group_id.size_of()
            + self.message_deduplication_id.size_of()
    }
}

impl EncodedLength for SendMessageEntry {
    fn encoded_length(&self) -> usize {
        self.message_body.len()
    }
}

impl Finalizable for SendMessageEntry {
    fn take_finalizers(&mut self) -> EventFinalizers {
        self.finalizers.take_finalizers()
    }
}

impl MetaDescriptive for SendMessageEntry {
    fn get_metadata(&self) -> &RequestMetadata {
        &self.metadata
    }

    fn metadata_mut(&mut self) -> &mut RequestMetadata {
        &mut self.metadata
    }
}

```

## High-Level Overview

**File Purpose** (from header comments):
[derive(Clone)]

**Rust Source File**

- Contains 3 struct definition(s)
- Contains 6 implementation block(s)
- Contains 10 function(s)
- Uses derive macros

## Detailed Walkthrough

No public items found.

## Code Structure

**Imports/Dependencies**: 3 import statements

## Dependencies and Related Files

No explicit file references found.

## Usage Examples

No usage examples found in file.

## Performance & Security Notes

No specific performance or security notes.

## Testing

No test information available.

---
*Generated by Repo Book Generator on 2025-11-19T02:19:47.204413*
