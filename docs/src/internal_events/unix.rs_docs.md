# Documentation: src/internal_events/unix.rs

## File Metadata
- **Path**: `src/internal_events/unix.rs`
- **Type**: .rs
- **Size**: 4,131 characters, 149 lines
- **Words**: ~361 words

## Original Source

```rust
#![allow(dead_code)] // TODO requires optional feature compilation

use std::{io::Error, path::Path};

use metrics::counter;
use vector_lib::internal_event::{
    ComponentEventsDropped, InternalEvent, UNINTENTIONAL, error_stage, error_type,
};

use crate::internal_events::SocketOutgoingConnectionError;

#[derive(Debug)]
pub struct UnixSocketConnectionEstablished<'a> {
    pub path: &'a std::path::Path,
}

impl InternalEvent for UnixSocketConnectionEstablished<'_> {
    fn emit(self) {
        debug!(message = "Connected.", path = ?self.path);
        counter!("connection_established_total", "mode" => "unix").increment(1);
    }
}

#[derive(Debug)]
pub struct UnixSocketOutgoingConnectionError<E> {
    pub error: E,
}

impl<E: std::error::Error> InternalEvent for UnixSocketOutgoingConnectionError<E> {
    fn emit(self) {
        // ## skip check-duplicate-events ##
        // ## skip check-validity-events ##
        emit!(SocketOutgoingConnectionError { error: self.error });
    }
}

#[cfg(all(
    unix,
    any(feature = "sources-utils-net-unix", feature = "sources-dnstap")
))]
#[derive(Debug)]
pub struct UnixSocketError<'a, E> {
    pub(crate) error: &'a E,
    pub path: &'a std::path::Path,
}

#[cfg(all(
    unix,
    any(feature = "sources-utils-net-unix", feature = "sources-dnstap")
))]
impl<E: std::fmt::Display> InternalEvent for UnixSocketError<'_, E> {
    fn emit(self) {
        error!(
            message = "Unix socket error.",
            error = %self.error,
            path = ?self.path,
            error_type = error_type::CONNECTION_FAILED,
            stage = error_stage::PROCESSING,
        );
        counter!(
            "component_errors_total",
            "error_type" => error_type::CONNECTION_FAILED,
            "stage" => error_stage::PROCESSING,
        )
        .increment(1);
    }
}

#[derive(Debug)]
pub struct UnixSocketSendError<'a, E> {
    pub(crate) error: &'a E,
    pub path: &'a std::path::Path,
}

impl<E: std::fmt::Display> InternalEvent for UnixSocketSendError<'_, E> {
    fn emit(self) {
        let reason = "Unix socket send error.";
        error!(
            message = reason,
            error = %self.error,
            path = ?self.path,
            error_type = error_type::WRITER_FAILED,
            stage = error_stage::SENDING,
        );
        counter!(
            "component_errors_total",
            "error_type" => error_type::WRITER_FAILED,
            "stage" => error_stage::SENDING,
        )
        .increment(1);

        emit!(ComponentEventsDropped::<UNINTENTIONAL> { count: 1, reason });
    }
}

#[derive(Debug)]
pub struct UnixSendIncompleteError {
    pub data_size: usize,
    pub sent: usize,
}

impl InternalEvent for UnixSendIncompleteError {
    fn emit(self) {
        let reason = "Could not send all data in one Unix datagram.";
        error!(
            message = reason,
            data_size = self.data_size,
            sent = self.sent,
            dropped = self.data_size - self.sent,
            error_type = error_type::WRITER_FAILED,
            stage = error_stage::SENDING,
        );
        counter!(
            "component_errors_total",
            "error_type" => error_type::WRITER_FAILED,
            "stage" => error_stage::SENDING,
        )
        .increment(1);

        emit!(ComponentEventsDropped::<UNINTENTIONAL> { count: 1, reason });
    }
}

#[derive(Debug)]
pub struct UnixSocketFileDeleteError<'a> {
    pub path: &'a Path,
    pub error: Error,
}

impl InternalEvent for UnixSocketFileDeleteError<'_> {
    fn emit(self) {
        error!(
            message = "Failed in deleting unix socket file.",
            path = %self.path.display(),
            error = %self.error,
            error_code = "delete_socket_file",
            error_type = error_type::WRITER_FAILED,
            stage = error_stage::PROCESSING,
        );
        counter!(
            "component_errors_total",
            "error_code" => "delete_socket_file",
            "error_type" => error_type::WRITER_FAILED,
            "stage" => error_stage::PROCESSING,
        )
        .increment(1);
    }
}

```

## High-Level Overview

**File Purpose** (from header comments):
![allow(dead_code)] // TODO requires optional feature compilation

**Rust Source File**

- Contains 6 struct definition(s)
- Contains 3 implementation block(s)
- Contains 6 function(s)
- Uses derive macros

## Detailed Walkthrough

- **UnixSocketConnectionEstablished** (struct): Public struct
- **UnixSocketOutgoingConnectionError** (struct): Public struct
- **UnixSocketError** (struct): Public struct
- **UnixSocketSendError** (struct): Public struct
- **UnixSendIncompleteError** (struct): Public struct
- **UnixSocketFileDeleteError** (struct): Public struct

## Code Structure

**Imports/Dependencies**: 4 import statements

## Dependencies and Related Files

- Module: `internal_events::SocketOutgoingConnectionError`

## Usage Examples

No usage examples found in file.

## Performance & Security Notes

No specific performance or security notes.

## Testing

No test information available.

---
*Generated by Repo Book Generator on 2025-11-19T02:19:47.752829*
