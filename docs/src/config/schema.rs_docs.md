# Documentation: src/config/schema.rs

## File Metadata
- **Path**: `src/config/schema.rs`
- **Type**: .rs
- **Size**: 4,658 characters, 160 lines
- **Words**: ~371 words

## Original Source

```rust
use vector_lib::{config::LogNamespace, configurable::configurable_component};

pub(crate) use crate::schema::Definition;

/// Schema options.
#[configurable_component]
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
#[serde(default, deny_unknown_fields)]
pub struct Options {
    /// Whether or not schema is enabled.
    #[serde(default = "default_enabled")]
    pub enabled: bool,

    /// Whether or not schema validation is enabled.
    #[serde(default = "default_validation")]
    pub validation: bool,

    /// Whether or not to enable log namespacing.
    pub log_namespace: Option<bool>,
}

impl Options {
    /// Gets the value of the globally configured log namespace, or the default if it wasn't set.
    pub fn log_namespace(self) -> LogNamespace {
        self.log_namespace
            .map_or(LogNamespace::Legacy, |use_vector_namespace| {
                use_vector_namespace.into()
            })
    }

    /// Merges two schema options together.
    pub fn append(&mut self, with: Self, errors: &mut Vec<String>) {
        if self.log_namespace.is_some()
            && with.log_namespace.is_some()
            && self.log_namespace != with.log_namespace
        {
            errors.push(
                format!("conflicting values for 'log_namespace' found. Both {:?} and {:?} used in the same component",
                        self.log_namespace(), with.log_namespace())
            );
        }
        if let Some(log_namespace) = with.log_namespace {
            self.log_namespace = Some(log_namespace);
        }

        // If either config enables these flags, it is enabled.
        self.enabled |= with.enabled;
        self.validation |= with.validation;
    }
}

impl Default for Options {
    fn default() -> Self {
        Self {
            enabled: default_enabled(),
            validation: default_validation(),
            log_namespace: None,
        }
    }
}

const fn default_enabled() -> bool {
    false
}

const fn default_validation() -> bool {
    false
}

#[cfg(test)]
mod test {
    use super::*;

    #[test]
    fn test_append() {
        for (test, mut a, b, expected) in [
            (
                "enable log namespacing",
                Options {
                    enabled: false,
                    validation: false,
                    log_namespace: None,
                },
                Options {
                    enabled: false,
                    validation: false,
                    log_namespace: Some(true),
                },
                Some(Options {
                    enabled: false,
                    validation: false,
                    log_namespace: Some(true),
                }),
            ),
            (
                "log namespace conflict",
                Options {
                    enabled: false,
                    validation: false,
                    log_namespace: Some(false),
                },
                Options {
                    enabled: false,
                    validation: false,
                    log_namespace: Some(true),
                },
                None,
            ),
            (
                "enable schemas",
                Options {
                    enabled: false,
                    validation: false,
                    log_namespace: None,
                },
                Options {
                    enabled: true,
                    validation: false,
                    log_namespace: None,
                },
                Some(Options {
                    enabled: true,
                    validation: false,
                    log_namespace: None,
                }),
            ),
            (
                "enable sink requirements",
                Options {
                    enabled: false,
                    validation: false,
                    log_namespace: None,
                },
                Options {
                    enabled: false,
                    validation: true,
                    log_namespace: None,
                },
                Some(Options {
                    enabled: false,
                    validation: true,
                    log_namespace: None,
                }),
            ),
        ] {
            let mut errors = vec![];
            a.append(b, &mut errors);
            if errors.is_empty() {
                assert_eq!(Some(a), expected, "result mismatch: {test}");
            } else {
                assert_eq!(
                    errors.is_empty(),
                    expected.is_some(),
                    "error mismatch: {test}"
                );
            }
        }
    }
}

```

## High-Level Overview

**File Purpose** (from header comments):
Schema options.
[configurable_component]
[derive(Clone, Copy, Debug, Eq, PartialEq)]
[serde(default, deny_unknown_fields)]

**Rust Source File**

- Contains 1 struct definition(s)
- Contains 2 implementation block(s)
- Contains 6 function(s)
- Contains 1 test(s)
- Uses derive macros

## Detailed Walkthrough

- **Options** (struct): Public struct
- **log_namespace** (fn): Public fn
- **append** (fn): Public fn

## Code Structure

**Imports/Dependencies**: 1 import statements
**Modules**: test

## Dependencies and Related Files

- Module: `schema::Definition`

## Usage Examples

**Tests found**: 1 test functions
- `test_append`

## Performance & Security Notes

**Performance**: Uses heap-allocated collections

## Testing

**Test Coverage**: Contains 1 unit test(s)

To run tests:
```bash
cargo test
```

---
*Generated by Repo Book Generator on 2025-11-19T02:19:48.647313*
