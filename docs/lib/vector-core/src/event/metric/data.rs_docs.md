# Documentation: lib/vector-core/src/event/metric/data.rs

## File Metadata
- **Path**: `lib/vector-core/src/event/metric/data.rs`
- **Type**: .rs
- **Size**: 5,532 characters, 174 lines
- **Words**: ~639 words

## Original Source

```rust
use std::num::NonZeroU32;

use chrono::{DateTime, Utc};
use vector_common::byte_size_of::ByteSizeOf;
use vector_config::configurable_component;

use super::{MetricKind, MetricValue};

/// Metric data.
#[configurable_component]
#[derive(Clone, Debug, PartialEq)]
pub struct MetricData {
    #[serde(flatten)]
    pub time: MetricTime,

    #[configurable(derived)]
    pub kind: MetricKind,

    #[serde(flatten)]
    pub value: MetricValue,
}

/// Metric time.
#[configurable_component]
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct MetricTime {
    /// The timestamp of when the metric was created.
    ///
    /// Metrics may sometimes have no timestamp, or have no meaningful value if the metric is an
    /// aggregation or transformed heavily enough from its original form such that the original
    /// timestamp would not represent a meaningful value.
    #[serde(skip_serializing_if = "Option::is_none")]
    pub timestamp: Option<DateTime<Utc>>,

    /// The interval, in milliseconds, of this metric.
    ///
    /// Intervals represent the time window over which this metric applies, and is generally only
    /// used for tracking rates (change over time) on counters.
    #[serde(skip_serializing_if = "Option::is_none")]
    pub interval_ms: Option<NonZeroU32>,
}

impl MetricData {
    /// Gets a reference to the timestamp for this data, if available.
    pub fn timestamp(&self) -> Option<&DateTime<Utc>> {
        self.time.timestamp.as_ref()
    }

    /// Gets a reference to the value of this data.
    pub fn value(&self) -> &MetricValue {
        &self.value
    }

    /// Gets a mutable reference to the value of this data.
    pub fn value_mut(&mut self) -> &mut MetricValue {
        &mut self.value
    }

    /// Consumes this metric, returning it as an absolute metric.
    ///
    /// The `interval_ms` is set to `None`. If the metric was already absolute, nothing else is changed.
    #[must_use]
    pub fn into_absolute(self) -> Self {
        Self {
            time: MetricTime {
                timestamp: self.time.timestamp,
                interval_ms: None,
            },
            kind: MetricKind::Absolute,
            value: self.value,
        }
    }

    /// Consumes this metric, returning it as an incremental metric.
    ///
    /// If the metric was already incremental, nothing is changed.
    #[must_use]
    pub fn into_incremental(self) -> Self {
        Self {
            time: self.time,
            kind: MetricKind::Incremental,
            value: self.value,
        }
    }

    /// Creates a `MetricData` directly from the raw components of another `MetricData`.
    pub fn from_parts(time: MetricTime, kind: MetricKind, value: MetricValue) -> Self {
        Self { time, kind, value }
    }

    /// Decomposes a `MetricData` into its individual parts.
    pub fn into_parts(self) -> (MetricTime, MetricKind, MetricValue) {
        (self.time, self.kind, self.value)
    }

    /// Updates this metric by adding the value from `other`.
    #[must_use]
    pub fn update(&mut self, other: &Self) -> bool {
        let (new_ts, new_interval) = match (
            self.time.timestamp,
            self.time.interval_ms,
            other.time.timestamp,
            other.time.interval_ms,
        ) {
            (Some(t1), Some(i1), Some(t2), Some(i2)) => {
                let Ok(delta_t) =
                    TryInto::<u32>::try_into(t1.timestamp_millis().abs_diff(t2.timestamp_millis()))
                else {
                    return false;
                };

                if t1 > t2 {
                    // The interval window starts from the beginning of `other` (aka `t2`)
                    // and goes to the end of `self` (which is `t1 + i1`).
                    (Some(t2), NonZeroU32::new(delta_t + i1.get()))
                } else {
                    // The interval window starts from the beginning of `self` (aka `t1`)
                    // and goes to the end of `other` (which is `t2 + i2`).

                    (Some(t1), NonZeroU32::new(delta_t + i2.get()))
                }
            }
            (Some(t), _, None, _) | (None, _, Some(t), _) => (Some(t), None),
            (Some(t1), _, Some(t2), _) => (Some(t1.max(t2)), None),
            (_, _, _, _) => (None, None),
        };

        self.value.add(&other.value) && {
            self.time.timestamp = new_ts;
            self.time.interval_ms = new_interval;
            true
        }
    }

    /// Adds the data from the `other` metric to this one.
    ///
    /// The other metric must be incremental and contain the same value type as this one.
    #[must_use]
    pub fn add(&mut self, other: &Self) -> bool {
        other.kind == MetricKind::Incremental && self.update(other)
    }

    /// Subtracts the data from the `other` metric from this one.
    ///
    /// The other metric must contain the same value type as this one.
    #[must_use]
    pub fn subtract(&mut self, other: &Self) -> bool {
        self.value.subtract(&other.value)
    }

    /// Zeroes out the data in this metric.
    pub fn zero(&mut self) {
        self.value.zero();
    }
}

impl AsRef<MetricData> for MetricData {
    fn as_ref(&self) -> &Self {
        self
    }
}

impl PartialOrd for MetricData {
    fn partial_cmp(&self, other: &Self) -> Option<std::cmp::Ordering> {
        self.time.timestamp.partial_cmp(&other.time.timestamp)
    }
}

impl ByteSizeOf for MetricData {
    fn allocated_bytes(&self) -> usize {
        self.value.allocated_bytes()
    }
}

```

## High-Level Overview

**File Purpose** (from header comments):
Metric data.
[configurable_component]
[derive(Clone, Debug, PartialEq)]

**Rust Source File**

- Contains 2 struct definition(s)
- Contains 4 implementation block(s)
- Contains 14 function(s)
- Uses derive macros

## Detailed Walkthrough

- **MetricData** (struct): Public struct
- **MetricTime** (struct): Public struct
- **timestamp** (fn): Public fn
- **value** (fn): Public fn
- **value_mut** (fn): Public fn
- **into_absolute** (fn): Public fn
- **into_incremental** (fn): Public fn
- **from_parts** (fn): Public fn
- **into_parts** (fn): Public fn
- **update** (fn): Public fn
- **add** (fn): Public fn
- **subtract** (fn): Public fn
- **zero** (fn): Public fn

## Code Structure

**Imports/Dependencies**: 5 import statements

## Dependencies and Related Files

No explicit file references found.

## Usage Examples

No usage examples found in file.

## Performance & Security Notes

No specific performance or security notes.

## Testing

No test information available.

---
*Generated by Repo Book Generator on 2025-11-19T02:19:41.827039*
