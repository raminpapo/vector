# Documentation: src/internal_events/pulsar.rs

## File Metadata
- **Path**: `src/internal_events/pulsar.rs`
- **Type**: .rs
- **Size**: 4,234 characters, 137 lines
- **Words**: ~307 words

## Original Source

```rust
#![allow(dead_code)] // TODO requires optional feature compilation

#[cfg(feature = "sources-pulsar")]
use metrics::Counter;
use metrics::counter;
use vector_lib::internal_event::{
    ComponentEventsDropped, InternalEvent, UNINTENTIONAL, error_stage, error_type,
};

#[derive(Debug)]
pub struct PulsarSendingError {
    pub count: usize,
    pub error: vector_lib::Error,
}

impl InternalEvent for PulsarSendingError {
    fn emit(self) {
        let reason = "A Pulsar sink generated an error.";
        error!(
            message = reason,
            error = %self.error,
            error_type = error_type::REQUEST_FAILED,
            stage = error_stage::SENDING,
        );
        counter!(
            "component_errors_total",
            "error_type" => error_type::REQUEST_FAILED,
            "stage" => error_stage::SENDING,
        )
        .increment(1);
        emit!(ComponentEventsDropped::<UNINTENTIONAL> {
            count: self.count,
            reason,
        });
    }
}

pub struct PulsarPropertyExtractionError<F: std::fmt::Display> {
    pub property_field: F,
}

impl<F: std::fmt::Display> InternalEvent for PulsarPropertyExtractionError<F> {
    fn emit(self) {
        error!(
            message = "Failed to extract properties. Value should be a map of String -> Bytes.",
            error_code = "extracting_property",
            error_type = error_type::PARSER_FAILED,
            stage = error_stage::PROCESSING,
            property_field = %self.property_field,
        );
        counter!(
            "component_errors_total",
            "error_code" => "extracting_property",
            "error_type" => error_type::PARSER_FAILED,
            "stage" => error_stage::PROCESSING,
        )
        .increment(1);
    }
}

#[cfg(feature = "sources-pulsar")]
pub enum PulsarErrorEventType {
    Read,
    Ack,
    NAck,
}

#[cfg(feature = "sources-pulsar")]
pub struct PulsarErrorEventData {
    pub msg: String,
    pub error_type: PulsarErrorEventType,
}

#[cfg(feature = "sources-pulsar")]
registered_event!(
    PulsarErrorEvent => {
        ack_errors: Counter = counter!(
            "component_errors_total",
            "error_code" => "acknowledge_message",
            "error_type" => error_type::ACKNOWLEDGMENT_FAILED,
            "stage" => error_stage::RECEIVING,
        ),

        nack_errors: Counter = counter!(
            "component_errors_total",
            "error_code" => "negative_acknowledge_message",
            "error_type" => error_type::ACKNOWLEDGMENT_FAILED,
            "stage" => error_stage::RECEIVING,
        ),

        read_errors: Counter = counter!(
            "component_errors_total",
            "error_code" => "reading_message",
            "error_type" => error_type::READER_FAILED,
            "stage" => error_stage::RECEIVING,
        ),
    }

    fn emit(&self,error:PulsarErrorEventData) {
        match error.error_type{
            PulsarErrorEventType::Read => {
                error!(
                    message = "Failed to read message.",
                    error = error.msg,
                    error_code = "reading_message",
                    error_type = error_type::READER_FAILED,
                    stage = error_stage::RECEIVING,
                );

                self.read_errors.increment(1_u64);
            }
            PulsarErrorEventType::Ack => {
                error!(
                    message = "Failed to acknowledge message.",
                    error = error.msg,
                    error_code = "acknowledge_message",
                    error_type = error_type::ACKNOWLEDGMENT_FAILED,
                    stage = error_stage::RECEIVING,
                );

                self.ack_errors.increment(1_u64);
            }
            PulsarErrorEventType::NAck => {
                error!(
                    message = "Failed to negatively acknowledge message.",
                    error = error.msg,
                    error_code = "negative_acknowledge_message",
                    error_type = error_type::ACKNOWLEDGMENT_FAILED,
                    stage = error_stage::RECEIVING,
                );

                self.nack_errors.increment(1_u64);
            }
        }
    }
);

```

## High-Level Overview

**File Purpose** (from header comments):
![allow(dead_code)] // TODO requires optional feature compilation
[cfg(feature = "sources-pulsar")]

**Rust Source File**

- Contains 3 struct definition(s)
- Contains 1 enum definition(s)
- Contains 1 implementation block(s)
- Contains 3 function(s)
- Uses derive macros

## Detailed Walkthrough

- **PulsarSendingError** (struct): Public struct
- **PulsarPropertyExtractionError** (struct): Public struct
- **PulsarErrorEventType** (enum): Public enum
- **PulsarErrorEventData** (struct): Public struct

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
*Generated by Repo Book Generator on 2025-11-19T02:19:47.668242*
