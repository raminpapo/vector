# Documentation: src/internal_events/websocket_server.rs

## File Metadata
- **Path**: `src/internal_events/websocket_server.rs`
- **Type**: .rs
- **Size**: 3,924 characters, 131 lines
- **Words**: ~291 words

## Original Source

```rust
use std::{error::Error, fmt::Debug};

use metrics::{counter, gauge};
use vector_lib::internal_event::{InternalEvent, error_stage, error_type};

#[derive(Debug)]
pub struct WebSocketListenerConnectionEstablished {
    pub client_count: usize,
    pub extra_tags: Vec<(String, String)>,
}

impl InternalEvent for WebSocketListenerConnectionEstablished {
    fn emit(self) {
        debug!(
            message = format!(
                "Websocket client connected. Client count: {}",
                self.client_count
            )
        );
        counter!("connection_established_total", &self.extra_tags).increment(1);
        gauge!("active_clients", &self.extra_tags).set(self.client_count as f64);
    }

    fn name(&self) -> Option<&'static str> {
        Some("WebSocketListenerConnectionEstablished")
    }
}

#[derive(Debug)]
pub struct WebSocketListenerConnectionFailedError {
    pub error: Box<dyn Error>,
    pub extra_tags: Vec<(String, String)>,
}

impl InternalEvent for WebSocketListenerConnectionFailedError {
    fn emit(self) {
        error!(
            message = "WebSocket connection failed.",
            error = %self.error,
            error_code = "ws_connection_error",
            error_type = error_type::CONNECTION_FAILED,
            stage = error_stage::SENDING,
        );
        let mut all_tags = self.extra_tags.clone();
        all_tags.extend([
            ("error_code".to_string(), "ws_connection_failed".to_string()),
            (
                "error_type".to_string(),
                error_type::CONNECTION_FAILED.to_string(),
            ),
            ("stage".to_string(), error_stage::SENDING.to_string()),
        ]);
        // Tags required by `component_errors_total` are dynamically added above.
        // ## skip check-validity-events ##
        counter!("component_errors_total", &all_tags).increment(1);
    }

    fn name(&self) -> Option<&'static str> {
        Some("WsListenerConnectionFailed")
    }
}

#[derive(Debug)]
pub struct WebSocketListenerConnectionShutdown {
    pub client_count: usize,
    pub extra_tags: Vec<(String, String)>,
}

impl InternalEvent for WebSocketListenerConnectionShutdown {
    fn emit(self) {
        info!(
            message = format!(
                "Client connection closed. Client count: {}.",
                self.client_count
            )
        );
        counter!("connection_shutdown_total", &self.extra_tags).increment(1);
        gauge!("active_clients", &self.extra_tags).set(self.client_count as f64);
    }

    fn name(&self) -> Option<&'static str> {
        Some("WebSocketListenerConnectionShutdown")
    }
}

#[derive(Debug)]
pub struct WebSocketListenerSendError {
    pub error: Box<dyn Error>,
}

impl InternalEvent for WebSocketListenerSendError {
    fn emit(self) {
        error!(
            message = "WebSocket message send error.",
            error = %self.error,
            error_code = "ws_server_connection_error",
            error_type = error_type::WRITER_FAILED,
            stage = error_stage::SENDING,
        );
        counter!(
            "component_errors_total",
            "error_code" => "ws_server_connection_error",
            "error_type" => error_type::WRITER_FAILED,
            "stage" => error_stage::SENDING,
        )
        .increment(1);
    }

    fn name(&self) -> Option<&'static str> {
        Some("WsListenerConnectionError")
    }
}

#[derive(Debug)]
pub struct WebSocketListenerMessageSent {
    pub message_size: usize,
    pub extra_tags: Vec<(String, String)>,
}

impl InternalEvent for WebSocketListenerMessageSent {
    fn emit(self) {
        counter!("websocket_messages_sent_total", &self.extra_tags).increment(1);
        counter!("websocket_bytes_sent_total", &self.extra_tags)
            .increment(self.message_size as u64);
    }

    fn name(&self) -> Option<&'static str> {
        Some("WebSocketListenerMessageSent")
    }
}

```

## High-Level Overview

**File Purpose** (from header comments):
[derive(Debug)]

**Rust Source File**

- Contains 5 struct definition(s)
- Contains 5 implementation block(s)
- Contains 10 function(s)
- Uses derive macros

## Detailed Walkthrough

- **WebSocketListenerConnectionEstablished** (struct): Public struct
- **WebSocketListenerConnectionFailedError** (struct): Public struct
- **WebSocketListenerConnectionShutdown** (struct): Public struct
- **WebSocketListenerSendError** (struct): Public struct
- **WebSocketListenerMessageSent** (struct): Public struct

## Code Structure

**Imports/Dependencies**: 3 import statements

## Dependencies and Related Files

No explicit file references found.

## Usage Examples

No usage examples found in file.

## Performance & Security Notes

**Performance**: Uses cloning operations - verify necessity
**Performance**: Uses heap-allocated collections

## Testing

No test information available.

---
*Generated by Repo Book Generator on 2025-11-19T02:19:47.694943*
