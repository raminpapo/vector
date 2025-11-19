# Documentation: src/internal_events/log_to_metric.rs

## File Metadata
- **Path**: `src/internal_events/log_to_metric.rs`
- **Type**: .rs
- **Size**: 4,479 characters, 144 lines
- **Words**: ~364 words

## Original Source

```rust
use std::num::ParseFloatError;

use metrics::counter;
use vector_lib::internal_event::{
    ComponentEventsDropped, InternalEvent, UNINTENTIONAL, error_stage, error_type,
};

pub struct LogToMetricFieldNullError<'a> {
    pub field: &'a str,
}

impl InternalEvent for LogToMetricFieldNullError<'_> {
    fn emit(self) {
        let reason = "Unable to convert null field.";
        error!(
            message = reason,
            error_code = "field_null",
            error_type = error_type::CONDITION_FAILED,
            stage = error_stage::PROCESSING,
            null_field = %self.field
        );
        counter!(
            "component_errors_total",
            "error_code" => "field_null",
            "error_type" => error_type::CONDITION_FAILED,
            "stage" => error_stage::PROCESSING,
            "null_field" => self.field.to_string(),
        )
        .increment(1);

        emit!(ComponentEventsDropped::<UNINTENTIONAL> { count: 1, reason })
    }
}

pub struct LogToMetricParseFloatError<'a> {
    pub field: &'a str,
    pub error: ParseFloatError,
}

impl InternalEvent for LogToMetricParseFloatError<'_> {
    fn emit(self) {
        let reason = "Failed to parse field as float.";
        error!(
            message = reason,
            error = ?self.error,
            field = %self.field,
            error_code = "failed_parsing_float",
            error_type = error_type::PARSER_FAILED,
            stage = error_stage::PROCESSING
        );
        counter!(
            "component_errors_total",
            "error_code" => "failed_parsing_float",
            "error_type" => error_type::PARSER_FAILED,
            "stage" => error_stage::PROCESSING,
            "field" => self.field.to_string(),
        )
        .increment(1);

        emit!(ComponentEventsDropped::<UNINTENTIONAL> { count: 1, reason })
    }
}

//  Metric Metadata Events and Errors
pub struct MetricMetadataInvalidFieldValueError<'a> {
    pub field: &'a str,
    pub field_value: &'a str,
}

impl InternalEvent for MetricMetadataInvalidFieldValueError<'_> {
    fn emit(self) {
        let reason = "Field contained unsupported value.";
        error!(
            message = reason,
            field = %self.field,
            field_value = %self.field_value,
            error_code = "failed_parsing_float",
            error_type = error_type::PARSER_FAILED,
            stage = error_stage::PROCESSING
        );
        counter!(
            "component_errors_total",
            "error_code" => "invalid_field_value",
            "error_type" => error_type::PARSER_FAILED,
            "stage" => error_stage::PROCESSING,
            "field" => self.field.to_string(),
        )
        .increment(1);

        emit!(ComponentEventsDropped::<UNINTENTIONAL> { count: 1, reason })
    }
}

pub struct MetricMetadataParseError<'a> {
    pub field: &'a str,
    pub kind: &'a str,
}

impl InternalEvent for MetricMetadataParseError<'_> {
    fn emit(self) {
        let reason = "Failed to parse field as float.";
        error!(
            message = reason,
            field = %self.field,
            error_code = format!("failed_parsing_{}", self.kind),
            error_type = error_type::PARSER_FAILED,
            stage = error_stage::PROCESSING
        );
        counter!(
            "component_errors_total",
            "error_code" => format!("failed_parsing_{}", self.kind),
            "error_type" => error_type::PARSER_FAILED,
            "stage" => error_stage::PROCESSING,
            "field" => self.field.to_string(),
        )
        .increment(1);

        emit!(ComponentEventsDropped::<UNINTENTIONAL> { count: 1, reason })
    }
}

pub struct MetricMetadataMetricDetailsNotFoundError {}

impl InternalEvent for MetricMetadataMetricDetailsNotFoundError {
    fn emit(self) {
        let reason = "Missing required metric details. Required one of gauge, distribution, histogram, summary, counter";
        error!(
            message = reason,
            error_code = "missing_metric_details",
            error_type = error_type::PARSER_FAILED,
            stage = error_stage::PROCESSING
        );
        counter!(
            "component_errors_total",
            "error_code" => "missing_metric_details",
            "error_type" => error_type::PARSER_FAILED,
            "stage" => error_stage::PROCESSING,
        )
        .increment(1);

        emit!(ComponentEventsDropped::<UNINTENTIONAL> { count: 1, reason })
    }
}

```

## High-Level Overview

**Rust Source File**

- Contains 5 struct definition(s)
- Contains 5 implementation block(s)
- Contains 5 function(s)

## Detailed Walkthrough

- **LogToMetricFieldNullError** (struct): Public struct
- **LogToMetricParseFloatError** (struct): Public struct
- **MetricMetadataInvalidFieldValueError** (struct): Public struct
- **MetricMetadataParseError** (struct): Public struct
- **MetricMetadataMetricDetailsNotFoundError** (struct): Public struct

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
*Generated by Repo Book Generator on 2025-11-19T02:19:47.715196*
