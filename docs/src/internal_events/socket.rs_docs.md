# Documentation: src/internal_events/socket.rs

## File Metadata
- **Path**: `src/internal_events/socket.rs`
- **Type**: .rs
- **Size**: 6,446 characters, 235 lines
- **Words**: ~554 words

## Original Source

```rust
use std::net::Ipv4Addr;

use metrics::{counter, histogram};
use vector_lib::{
    internal_event::{
        ComponentEventsDropped, InternalEvent, UNINTENTIONAL, error_stage, error_type,
    },
    json_size::JsonSize,
};

#[derive(Debug, Clone, Copy, Eq, PartialEq)]
#[allow(dead_code)] // some features only use some variants
pub enum SocketMode {
    Tcp,
    Udp,
    Unix,
}

impl SocketMode {
    pub const fn as_str(self) -> &'static str {
        match self {
            Self::Tcp => "tcp",
            Self::Udp => "udp",
            Self::Unix => "unix",
        }
    }
}
#[derive(Debug)]
pub struct SocketBytesReceived {
    pub mode: SocketMode,
    pub byte_size: usize,
}

impl InternalEvent for SocketBytesReceived {
    fn emit(self) {
        let protocol = self.mode.as_str();
        trace!(
            message = "Bytes received.",
            byte_size = %self.byte_size,
            %protocol,
        );
        counter!(
            "component_received_bytes_total",
            "protocol" => protocol,
        )
        .increment(self.byte_size as u64);
        histogram!("component_received_bytes").record(self.byte_size as f64);
    }
}

#[derive(Debug)]
pub struct SocketEventsReceived {
    pub mode: SocketMode,
    pub byte_size: JsonSize,
    pub count: usize,
}

impl InternalEvent for SocketEventsReceived {
    fn emit(self) {
        let mode = self.mode.as_str();
        trace!(
            message = "Events received.",
            count = self.count,
            byte_size = self.byte_size.get(),
            %mode,
        );
        counter!("component_received_events_total", "mode" => mode).increment(self.count as u64);
        counter!("component_received_event_bytes_total", "mode" => mode)
            .increment(self.byte_size.get() as u64);
        histogram!("component_received_bytes", "mode" => mode).record(self.byte_size.get() as f64);
    }
}

#[derive(Debug)]
pub struct SocketBytesSent {
    pub mode: SocketMode,
    pub byte_size: usize,
}

impl InternalEvent for SocketBytesSent {
    fn emit(self) {
        let protocol = self.mode.as_str();
        trace!(
            message = "Bytes sent.",
            byte_size = %self.byte_size,
            %protocol,
        );
        counter!(
            "component_sent_bytes_total",
            "protocol" => protocol,
        )
        .increment(self.byte_size as u64);
    }
}

#[derive(Debug)]
pub struct SocketEventsSent {
    pub mode: SocketMode,
    pub count: u64,
    pub byte_size: JsonSize,
}

impl InternalEvent for SocketEventsSent {
    fn emit(self) {
        trace!(message = "Events sent.", count = %self.count, byte_size = %self.byte_size.get());
        counter!("component_sent_events_total", "mode" => self.mode.as_str()).increment(self.count);
        counter!("component_sent_event_bytes_total", "mode" => self.mode.as_str())
            .increment(self.byte_size.get() as u64);
    }
}

#[derive(Debug)]
pub struct SocketBindError<E> {
    pub mode: SocketMode,
    pub error: E,
}

impl<E: std::fmt::Display> InternalEvent for SocketBindError<E> {
    fn emit(self) {
        let mode = self.mode.as_str();
        error!(
            message = "Error binding socket.",
            error = %self.error,
            error_code = "socket_bind",
            error_type = error_type::IO_FAILED,
            stage = error_stage::INITIALIZING,
            %mode,
        );
        counter!(
            "component_errors_total",
            "error_code" => "socket_bind",
            "error_type" => error_type::IO_FAILED,
            "stage" => error_stage::INITIALIZING,
            "mode" => mode,
        )
        .increment(1);
    }
}

#[derive(Debug)]
pub struct SocketMulticastGroupJoinError<E> {
    pub error: E,
    pub group_addr: Ipv4Addr,
    pub interface: Ipv4Addr,
}

impl<E: std::fmt::Display> InternalEvent for SocketMulticastGroupJoinError<E> {
    fn emit(self) {
        // Multicast groups are only used in UDP mode
        let mode = SocketMode::Udp.as_str();
        let group_addr = self.group_addr.to_string();
        let interface = self.interface.to_string();

        error!(
            message = "Error joining multicast group.",
            error = %self.error,
            error_code = "socket_multicast_group_join",
            error_type = error_type::IO_FAILED,
            stage = error_stage::INITIALIZING,
            %mode,
            %group_addr,
            %interface,
        );
        counter!(
            "component_errors_total",
            "error_code" => "socket_multicast_group_join",
            "error_type" => error_type::IO_FAILED,
            "stage" => error_stage::INITIALIZING,
            "mode" => mode,
            "group_addr" => group_addr,
            "interface" => interface,
        )
        .increment(1);
    }
}

#[derive(Debug)]
pub struct SocketReceiveError<E> {
    pub mode: SocketMode,
    pub error: E,
}

impl<E: std::fmt::Display> InternalEvent for SocketReceiveError<E> {
    fn emit(self) {
        let mode = self.mode.as_str();
        error!(
            message = "Error receiving data.",
            error = %self.error,
            error_code = "socket_receive",
            error_type = error_type::READER_FAILED,
            stage = error_stage::RECEIVING,
            %mode,
        );
        counter!(
            "component_errors_total",
            "error_code" => "socket_receive",
            "error_type" => error_type::READER_FAILED,
            "stage" => error_stage::RECEIVING,
            "mode" => mode,
        )
        .increment(1);
    }
}

#[derive(Debug)]
pub struct SocketSendError<E> {
    pub mode: SocketMode,
    pub error: E,
}

impl<E: std::fmt::Display> InternalEvent for SocketSendError<E> {
    fn emit(self) {
        let mode = self.mode.as_str();
        let reason = "Error sending data.";
        error!(
            message = reason,
            error = %self.error,
            error_code = "socket_send",
            error_type = error_type::WRITER_FAILED,
            stage = error_stage::SENDING,
            %mode,
        );
        counter!(
            "component_errors_total",
            "error_code" => "socket_send",
            "error_type" => error_type::WRITER_FAILED,
            "stage" => error_stage::SENDING,
            "mode" => mode,
        )
        .increment(1);

        emit!(ComponentEventsDropped::<UNINTENTIONAL> { count: 1, reason });
    }
}

```

## High-Level Overview

**File Purpose** (from header comments):
[derive(Debug, Clone, Copy, Eq, PartialEq)]
[allow(dead_code)] // some features only use some variants

**Rust Source File**

- Contains 8 struct definition(s)
- Contains 1 enum definition(s)
- Contains 5 implementation block(s)
- Contains 9 function(s)
- Uses derive macros

## Detailed Walkthrough

- **SocketMode** (enum): Public enum
- **fn** (const): Public const
- **SocketBytesReceived** (struct): Public struct
- **SocketEventsReceived** (struct): Public struct
- **SocketBytesSent** (struct): Public struct
- **SocketEventsSent** (struct): Public struct
- **SocketBindError** (struct): Public struct
- **SocketMulticastGroupJoinError** (struct): Public struct
- **SocketReceiveError** (struct): Public struct
- **SocketSendError** (struct): Public struct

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
*Generated by Repo Book Generator on 2025-11-19T02:19:47.711743*
