# Documentation: lib/codecs/src/encoding/framing/framer.rs

## File Metadata
- **Path**: `lib/codecs/src/encoding/framing/framer.rs`
- **Type**: .rs
- **Size**: 7,107 characters, 213 lines
- **Words**: ~598 words

## Original Source

```rust
//! Configuration types for framing methods.

use bytes::BytesMut;
use vector_config::configurable_component;

use super::{
    BoxedFramer, BoxedFramingError, BytesEncoder, BytesEncoderConfig, CharacterDelimitedEncoder,
    CharacterDelimitedEncoderConfig, LengthDelimitedEncoder, LengthDelimitedEncoderConfig,
    NewlineDelimitedEncoder, NewlineDelimitedEncoderConfig, VarintLengthDelimitedEncoder,
    VarintLengthDelimitedEncoderConfig,
};

/// Framing configuration.
#[configurable_component]
#[derive(Clone, Debug, Eq, PartialEq)]
#[serde(tag = "method", rename_all = "snake_case")]
#[configurable(metadata(docs::enum_tag_description = "The framing method."))]
pub enum FramingConfig {
    /// Event data is not delimited at all.
    Bytes,

    /// Event data is delimited by a single ASCII (7-bit) character.
    CharacterDelimited(CharacterDelimitedEncoderConfig),

    /// Event data is prefixed with its length in bytes.
    ///
    /// The prefix is a 32-bit unsigned integer, little endian.
    LengthDelimited(LengthDelimitedEncoderConfig),

    /// Event data is delimited by a newline (LF) character.
    NewlineDelimited,

    /// Event data is prefixed with its length in bytes as a varint.
    ///
    /// This is compatible with protobuf's length-delimited encoding.
    VarintLengthDelimited(VarintLengthDelimitedEncoderConfig),
}

impl From<BytesEncoderConfig> for FramingConfig {
    fn from(_: BytesEncoderConfig) -> Self {
        Self::Bytes
    }
}

impl From<CharacterDelimitedEncoderConfig> for FramingConfig {
    fn from(config: CharacterDelimitedEncoderConfig) -> Self {
        Self::CharacterDelimited(config)
    }
}

impl From<LengthDelimitedEncoderConfig> for FramingConfig {
    fn from(config: LengthDelimitedEncoderConfig) -> Self {
        Self::LengthDelimited(config)
    }
}

impl From<NewlineDelimitedEncoderConfig> for FramingConfig {
    fn from(_: NewlineDelimitedEncoderConfig) -> Self {
        Self::NewlineDelimited
    }
}

impl From<VarintLengthDelimitedEncoderConfig> for FramingConfig {
    fn from(config: VarintLengthDelimitedEncoderConfig) -> Self {
        Self::VarintLengthDelimited(config)
    }
}

impl FramingConfig {
    /// Build the `Framer` from this configuration.
    pub fn build(&self) -> Framer {
        match self {
            FramingConfig::Bytes => Framer::Bytes(BytesEncoderConfig.build()),
            FramingConfig::CharacterDelimited(config) => Framer::CharacterDelimited(config.build()),
            FramingConfig::LengthDelimited(config) => Framer::LengthDelimited(config.build()),
            FramingConfig::NewlineDelimited => {
                Framer::NewlineDelimited(NewlineDelimitedEncoderConfig.build())
            }
            FramingConfig::VarintLengthDelimited(config) => {
                Framer::VarintLengthDelimited(config.build())
            }
        }
    }
}

/// Produce a byte stream from byte frames.
#[derive(Debug, Clone)]
pub enum Framer {
    /// Uses a `BytesEncoder` for framing.
    Bytes(BytesEncoder),
    /// Uses a `CharacterDelimitedEncoder` for framing.
    CharacterDelimited(CharacterDelimitedEncoder),
    /// Uses a `LengthDelimitedEncoder` for framing.
    LengthDelimited(LengthDelimitedEncoder),
    /// Uses a `NewlineDelimitedEncoder` for framing.
    NewlineDelimited(NewlineDelimitedEncoder),
    /// Uses a `VarintLengthDelimitedEncoder` for framing.
    VarintLengthDelimited(VarintLengthDelimitedEncoder),
    /// Uses an opaque `Encoder` implementation for framing.
    Boxed(BoxedFramer),
}

impl From<BytesEncoder> for Framer {
    fn from(encoder: BytesEncoder) -> Self {
        Self::Bytes(encoder)
    }
}

impl From<CharacterDelimitedEncoder> for Framer {
    fn from(encoder: CharacterDelimitedEncoder) -> Self {
        Self::CharacterDelimited(encoder)
    }
}

impl From<LengthDelimitedEncoder> for Framer {
    fn from(encoder: LengthDelimitedEncoder) -> Self {
        Self::LengthDelimited(encoder)
    }
}

impl From<NewlineDelimitedEncoder> for Framer {
    fn from(encoder: NewlineDelimitedEncoder) -> Self {
        Self::NewlineDelimited(encoder)
    }
}

impl From<VarintLengthDelimitedEncoder> for Framer {
    fn from(encoder: VarintLengthDelimitedEncoder) -> Self {
        Self::VarintLengthDelimited(encoder)
    }
}

impl From<BoxedFramer> for Framer {
    fn from(encoder: BoxedFramer) -> Self {
        Self::Boxed(encoder)
    }
}

impl tokio_util::codec::Encoder<()> for Framer {
    type Error = BoxedFramingError;

    fn encode(&mut self, _: (), buffer: &mut BytesMut) -> Result<(), Self::Error> {
        match self {
            Framer::Bytes(framer) => framer.encode((), buffer),
            Framer::CharacterDelimited(framer) => framer.encode((), buffer),
            Framer::LengthDelimited(framer) => framer.encode((), buffer),
            Framer::NewlineDelimited(framer) => framer.encode((), buffer),
            Framer::VarintLengthDelimited(framer) => framer.encode((), buffer),
            Framer::Boxed(framer) => framer.encode((), buffer),
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_framing_config_build() {
        // Test that FramingConfig can be built to create Framers
        let config = FramingConfig::NewlineDelimited;
        let framer = config.build();
        assert!(matches!(framer, Framer::NewlineDelimited(_)));

        let config = FramingConfig::Bytes;
        let framer = config.build();
        assert!(matches!(framer, Framer::Bytes(_)));
    }

    #[test]
    fn test_framing_config_from_encoder_config() {
        // Test that FramingConfig can be created from encoder configs
        let bytes_config = BytesEncoderConfig;
        let framing_config: FramingConfig = bytes_config.into();
        assert!(matches!(framing_config, FramingConfig::Bytes));

        let newline_config = NewlineDelimitedEncoderConfig;
        let framing_config: FramingConfig = newline_config.into();
        assert!(matches!(framing_config, FramingConfig::NewlineDelimited));
    }

    #[test]
    fn test_framer_from_encoder() {
        // Test that Framer can be created from encoders
        let bytes_encoder = BytesEncoderConfig.build();
        let framer: Framer = bytes_encoder.into();
        assert!(matches!(framer, Framer::Bytes(_)));

        let newline_encoder = NewlineDelimitedEncoderConfig.build();
        let framer: Framer = newline_encoder.into();
        assert!(matches!(framer, Framer::NewlineDelimited(_)));
    }

    #[test]
    fn test_framing_config_equality() {
        // Test that FramingConfig can be compared for equality
        let config1 = FramingConfig::NewlineDelimited;
        let config2 = FramingConfig::NewlineDelimited;
        assert_eq!(config1, config2);

        let config3 = FramingConfig::Bytes;
        assert_ne!(config1, config3);
    }

    #[test]
    fn test_framing_config_clone() {
        // Test that FramingConfig can be cloned
        let config = FramingConfig::LengthDelimited(LengthDelimitedEncoderConfig::default());
        let cloned = config.clone();
        assert_eq!(config, cloned);
    }
}

```

## High-Level Overview

**File Purpose** (from header comments):
! Configuration types for framing methods.

**Rust Source File**

- Contains 2 enum definition(s)
- Contains 13 implementation block(s)
- Contains 18 function(s)
- Contains 5 test(s)
- Uses derive macros

## Detailed Walkthrough

- **FramingConfig** (enum): Public enum
- **build** (fn): Public fn
- **Framer** (enum): Public enum

## Code Structure

**Imports/Dependencies**: 3 import statements
**Modules**: tests

## Dependencies and Related Files

No explicit file references found.

## Usage Examples

**Tests found**: 5 test functions
- `test_framing_config_build`
- `test_framing_config_from_encoder_config`
- `test_framer_from_encoder`
- `test_framing_config_equality`
- `test_framing_config_clone`

## Performance & Security Notes

**Performance**: Uses cloning operations - verify necessity

## Testing

**Test Coverage**: Contains 5 unit test(s)

To run tests:
```bash
cargo test
```

---
*Generated by Repo Book Generator on 2025-11-19T02:19:41.378664*
