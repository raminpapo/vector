# Documentation: src/sources/okta/tests.rs

## File Metadata
- **Path**: `src/sources/okta/tests.rs`
- **Type**: .rs
- **Size**: 8,609 characters, 247 lines
- **Words**: ~509 words

## Original Source

```rust
use std::sync::{
    Arc,
    atomic::{AtomicBool, Ordering},
};

use tokio::time::Duration;
use vector_lib::{config::LogNamespace, event::Event};
use warp::Filter;

use crate::{
    components::validation::prelude::*,
    config::log_schema,
    sources::okta::OktaConfig,
    test_util::{
        addr::next_addr,
        components::{HTTP_PULL_SOURCE_TAGS, run_and_assert_source_compliance},
        test_generate_config, wait_for_tcp,
    },
};

pub(crate) const INTERVAL: Duration = Duration::from_secs(10);

pub(crate) const TIMEOUT: Duration = Duration::from_secs(1);

/// The happy path should yield at least one event and must emit the required internal events for sources.
pub(crate) async fn run_compliance(config: OktaConfig) -> Vec<Event> {
    let events =
        run_and_assert_source_compliance(config, Duration::from_secs(5), &HTTP_PULL_SOURCE_TAGS)
            .await;

    assert!(!events.is_empty());

    events
}

#[test]
fn okta_generate_config() {
    test_generate_config::<OktaConfig>();
}

impl ValidatableComponent for OktaConfig {
    fn validation_configuration() -> ValidationConfiguration {
        let config = Self {
            domain: "foo.okta.com".to_string(),
            token: "token".to_string(),
            interval: Duration::from_secs(1),
            timeout: Duration::from_secs(1),
            ..Default::default()
        };
        let log_namespace: LogNamespace = config.log_namespace.unwrap_or_default().into();

        ValidationConfiguration::from_source(
            Self::NAME,
            log_namespace,
            vec![ComponentTestCaseConfig::from_source(config, None, None)],
        )
    }
}

register_validatable_component!(OktaConfig);

#[tokio::test]
async fn okta_compliance() {
    let (_guard, in_addr) = next_addr();

    let dummy_endpoint = warp::path!("api" / "v1" / "logs")
        .and(warp::query::<std::collections::HashMap<String, String>>())
        .map({
            move |q: std::collections::HashMap<String, String>| match q.get("after") {
                None => warp::http::Response::builder()
                    .header("Content-Type", "application/json")
                    .header(
                        "link",
                        format!("<http://{in_addr}/api/v1/logs?after=xyz>; rel=\"next\""),
                    )
                    .body(r#"[{"data":"foo"},{"data":"bar"}]"#)
                    .unwrap(),
                Some(_) => warp::http::Response::builder()
                    .header("Content-Type", "application/json")
                    .header(
                        "link",
                        format!("<http://{in_addr}/api/v1/logs?after=xyz>; rel=\"next\""),
                    )
                    .body(r#"[]"#)
                    .unwrap(),
            }
        });

    tokio::spawn(warp::serve(dummy_endpoint).run(in_addr));
    wait_for_tcp(in_addr).await;

    let events = run_compliance(OktaConfig {
        domain: format!("http://{in_addr}"),
        token: "token".to_string(),
        interval: INTERVAL,
        timeout: TIMEOUT,
        log_namespace: None,
        ..Default::default()
    })
    .await;

    assert_eq!(events.len(), 2);

    for event in events.iter() {
        assert_eq!(
            event.as_log()[log_schema().source_type_key().unwrap().to_string()],
            OktaConfig::NAME.into()
        );
    }
    let log_event = events[0].as_log();
    assert_eq!(
        log_event
            .get("data")
            .expect("data must be available")
            .as_str()
            .unwrap(),
        "foo"
    );
}

#[tokio::test]
async fn okta_follows_rel() {
    let (_guard, addr) = next_addr();

    let dummy_endpoint = warp::path!("api" / "v1" / "logs")
        .and(warp::query::<std::collections::HashMap<String, String>>())
        .map({
            move |q: std::collections::HashMap<String, String>| match q.get("after") {
                None => warp::http::Response::builder()
                    .header("Content-Type", "application/json")
                    .header(
                        "link",
                        format!("<http://{addr}/api/v1/logs?after=bar>; rel=\"next\""),
                    )
                    .body(r#"[{"data":"foo"}]"#)
                    .unwrap(),
                Some(after) if after == "bar" => warp::http::Response::builder()
                    .header("Content-Type", "application/json")
                    .header(
                        "link",
                        format!("<http://{addr}/api/v1/logs?after=baz>; rel=\"next\""),
                    )
                    .body(r#"[{"data":"bar"}]"#)
                    .unwrap(),
                Some(after) if after == "baz" => warp::http::Response::builder()
                    .header("Content-Type", "application/json")
                    .header(
                        "link",
                        format!("<http://{addr}/api/v1/logs?after=quux>; rel=\"next\""),
                    )
                    .body(r#"[]"#)
                    .unwrap(),
                Some(_) => panic!("following Link header with zero length reply"),
            }
        });

    tokio::spawn(warp::serve(dummy_endpoint).run(addr));
    wait_for_tcp(addr).await;

    let events = run_compliance(OktaConfig {
        domain: format!("http://{addr}"),
        token: "token".to_string(),
        interval: INTERVAL,
        timeout: TIMEOUT,
        log_namespace: None,
        ..Default::default()
    })
    .await;

    assert_eq!(events.len(), 2);

    for event in events.iter() {
        assert_eq!(
            event.as_log()[log_schema().source_type_key().unwrap().to_string()],
            OktaConfig::NAME.into()
        );
    }
    assert_eq!(events[0].as_log()["data"].as_str().unwrap(), "foo");
    assert_eq!(events[1].as_log()["data"].as_str().unwrap(), "bar");
}

#[tokio::test]
async fn okta_persists_rel() {
    // the client follows `next` links; on the next interval it should pick up where it left off
    // and not start over from the beginning
    let (_guard, addr) = next_addr();

    let init_guard: Arc<AtomicBool> = Arc::new(AtomicBool::new(false));

    // the first request sets `seen` but returns 0 events, ending the inner stream,
    // the next interval should pick up where it left off
    let dummy_endpoint = warp::path!("api" / "v1" / "logs")
        .and(warp::query::<std::collections::HashMap<String, String>>())
        .map({
            move |q: std::collections::HashMap<String, String>| match q.get("after") {
                None => warp::http::Response::builder()
                    .header("Content-Type", "application/json")
                    .header(
                        "link",
                        format!("<http://{addr}/api/v1/logs?after=test>; rel=\"next\""),
                    )
                    .body(r#"[{"data":"foo"}]"#)
                    .unwrap(),
                Some(after) if after == "test" => {
                    let initialized = init_guard.swap(true, Ordering::Relaxed);
                    if !initialized {
                        warp::http::Response::builder()
                            .header("Content-Type", "application/json")
                            .header(
                                "link",
                                format!("<http://{addr}/api/v1/logs?after=test>; rel=\"next\""),
                            )
                            .body(r#"[]"#)
                            .unwrap()
                    } else {
                        warp::http::Response::builder()
                            .header("Content-Type", "application/json")
                            .header(
                                "link",
                                format!("<http://{addr}/api/v1/logs?after=end>; rel=\"next\""),
                            )
                            .body(r#"[{"initialized":"true"}]"#)
                            .unwrap()
                    }
                }
                Some(_) => warp::http::Response::builder()
                    .header("Content-Type", "application/json")
                    .body(r#"[]"#)
                    .unwrap(),
            }
        });

    tokio::spawn(warp::serve(dummy_endpoint).run(addr));
    wait_for_tcp(addr).await;

    let events = run_compliance(OktaConfig {
        domain: format!("http://{addr}"),
        token: "token".to_string(),
        interval: Duration::from_secs(1),
        timeout: Duration::from_millis(100),
        ..Default::default()
    })
    .await;

    assert_eq!(events.len(), 2);
}

```

## High-Level Overview

**File Purpose** (from header comments):
The happy path should yield at least one event and must emit the required internal events for sources.

**Rust Source File**

- Contains 1 implementation block(s)
- Contains 6 function(s)
- Contains 1 test(s)
- Uses async/await
- Async runtime dependencies detected

## Detailed Walkthrough

No public items found.

## Code Structure

**Imports/Dependencies**: 5 import statements

## Dependencies and Related Files

No explicit file references found.

## Usage Examples

**Tests found**: 1 test functions
- `okta_generate_config`

## Performance & Security Notes

⚠️ **Security**: File may contain sensitive data references
**Performance**: Async operations - requires async runtime
**Performance**: Uses heap-allocated collections

## Testing

**Test Coverage**: Contains 1 unit test(s)

To run tests:
```bash
cargo test
```

**Note**: This appears to be a test file

---
*Generated by Repo Book Generator on 2025-11-19T02:19:48.430203*
