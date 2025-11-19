# Documentation: lib/vector-config-common/src/constants.rs

## File Metadata
- **Path**: `lib/vector-config-common/src/constants.rs`
- **Type**: .rs
- **Size**: 4,005 characters, 102 lines
- **Words**: ~357 words

## Original Source

```rust
use serde_json::Value;
use syn::Path;

pub const COMPONENT_TYPE_API: &str = "api";
pub const COMPONENT_TYPE_ENRICHMENT_TABLE: &str = "enrichment_table";
pub const COMPONENT_TYPE_PROVIDER: &str = "provider";
pub const COMPONENT_TYPE_SECRETS: &str = "secrets";
pub const COMPONENT_TYPE_SINK: &str = "sink";
pub const COMPONENT_TYPE_SOURCE: &str = "source";
pub const COMPONENT_TYPE_TRANSFORM: &str = "transform";
pub const COMPONENT_TYPE_GLOBAL_OPTION: &str = "global_option";
pub const DOCS_META_ADDITIONAL_PROPS_DESC: &str = "docs::additional_props_description";
pub const DOCS_META_ADVANCED: &str = "docs::advanced";
pub const DOCS_META_COMPONENT_BASE_TYPE: &str = "docs::component_base_type";
pub const DOCS_META_COMPONENT_NAME: &str = "docs::component_name";
pub const DOCS_META_COMPONENT_TYPE: &str = "docs::component_type";
pub const DOCS_META_ENUM_CONTENT_FIELD: &str = "docs::enum_content_field";
pub const DOCS_META_ENUM_TAG_DESCRIPTION: &str = "docs::enum_tag_description";
pub const DOCS_META_ENUM_TAG_FIELD: &str = "docs::enum_tag_field";
pub const DOCS_META_ENUM_TAGGING: &str = "docs::enum_tagging";
pub const DOCS_META_EXAMPLES: &str = "docs::examples";
pub const DOCS_META_HIDDEN: &str = "docs::hidden";
pub const DOCS_META_HUMAN_NAME: &str = "docs::human_name";
pub const DOCS_META_NUMERIC_TYPE: &str = "docs::numeric_type";
pub const DOCS_META_OPTIONAL: &str = "docs::optional";
pub const DOCS_META_COMMON: &str = "docs::common";
pub const DOCS_META_REQUIRED: &str = "docs::required";
pub const DOCS_META_SYNTAX_OVERRIDE: &str = "docs::syntax_override";
pub const DOCS_META_TEMPLATEABLE: &str = "docs::templateable";
pub const DOCS_META_TYPE_OVERRIDE: &str = "docs::type_override";
pub const DOCS_META_TYPE_UNIT: &str = "docs::type_unit";
pub const LOGICAL_NAME: &str = "logical_name";
pub const METADATA: &str = "_metadata";

/// Well-known component types.
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub enum ComponentType {
    Api,
    EnrichmentTable,
    GlobalOption,
    Provider,
    Secrets,
    Sink,
    Source,
    Transform,
}

impl ComponentType {
    /// Gets the type of this component as a string.
    pub const fn as_str(&self) -> &'static str {
        match self {
            ComponentType::Api => COMPONENT_TYPE_API,
            ComponentType::EnrichmentTable => COMPONENT_TYPE_ENRICHMENT_TABLE,
            ComponentType::GlobalOption => COMPONENT_TYPE_GLOBAL_OPTION,
            ComponentType::Provider => COMPONENT_TYPE_PROVIDER,
            ComponentType::Secrets => COMPONENT_TYPE_SECRETS,
            ComponentType::Sink => COMPONENT_TYPE_SINK,
            ComponentType::Source => COMPONENT_TYPE_SOURCE,
            ComponentType::Transform => COMPONENT_TYPE_TRANSFORM,
        }
    }

    pub fn is_valid_type(path: &Path) -> bool {
        ComponentType::try_from(path).is_ok()
    }
}

impl<'a> TryFrom<&'a str> for ComponentType {
    type Error = ();

    fn try_from(value: &'a str) -> Result<Self, Self::Error> {
        match value {
            COMPONENT_TYPE_API => Ok(ComponentType::Api),
            COMPONENT_TYPE_ENRICHMENT_TABLE => Ok(ComponentType::EnrichmentTable),
            COMPONENT_TYPE_GLOBAL_OPTION => Ok(ComponentType::GlobalOption),
            COMPONENT_TYPE_PROVIDER => Ok(ComponentType::Provider),
            COMPONENT_TYPE_SECRETS => Ok(ComponentType::Secrets),
            COMPONENT_TYPE_SINK => Ok(ComponentType::Sink),
            COMPONENT_TYPE_SOURCE => Ok(ComponentType::Source),
            COMPONENT_TYPE_TRANSFORM => Ok(ComponentType::Transform),
            _ => Err(()),
        }
    }
}

impl<'a> TryFrom<&'a Path> for ComponentType {
    type Error = ();

    fn try_from(path: &'a Path) -> Result<Self, Self::Error> {
        path.get_ident()
            .ok_or(())
            .map(|id| id.to_string())
            .and_then(|s| Self::try_from(s.as_str()))
    }
}

impl From<&ComponentType> for Value {
    fn from(value: &ComponentType) -> Self {
        Value::String(value.as_str().to_string())
    }
}

```

## High-Level Overview

**File Purpose** (from header comments):
Well-known component types.
[derive(Clone, Copy, Debug, Eq, PartialEq)]

**Rust Source File**

- Contains 1 enum definition(s)
- Contains 2 implementation block(s)
- Contains 5 function(s)
- Uses derive macros

## Detailed Walkthrough

- **COMPONENT_TYPE_API** (const): Public const
- **COMPONENT_TYPE_ENRICHMENT_TABLE** (const): Public const
- **COMPONENT_TYPE_PROVIDER** (const): Public const
- **COMPONENT_TYPE_SECRETS** (const): Public const
- **COMPONENT_TYPE_SINK** (const): Public const
- **COMPONENT_TYPE_SOURCE** (const): Public const
- **COMPONENT_TYPE_TRANSFORM** (const): Public const
- **COMPONENT_TYPE_GLOBAL_OPTION** (const): Public const
- **DOCS_META_ADDITIONAL_PROPS_DESC** (const): Public const
- **DOCS_META_ADVANCED** (const): Public const
- **DOCS_META_COMPONENT_BASE_TYPE** (const): Public const
- **DOCS_META_COMPONENT_NAME** (const): Public const
- **DOCS_META_COMPONENT_TYPE** (const): Public const
- **DOCS_META_ENUM_CONTENT_FIELD** (const): Public const
- **DOCS_META_ENUM_TAG_DESCRIPTION** (const): Public const
- **DOCS_META_ENUM_TAG_FIELD** (const): Public const
- **DOCS_META_ENUM_TAGGING** (const): Public const
- **DOCS_META_EXAMPLES** (const): Public const
- **DOCS_META_HIDDEN** (const): Public const
- **DOCS_META_HUMAN_NAME** (const): Public const
- **DOCS_META_NUMERIC_TYPE** (const): Public const
- **DOCS_META_OPTIONAL** (const): Public const
- **DOCS_META_COMMON** (const): Public const
- **DOCS_META_REQUIRED** (const): Public const
- **DOCS_META_SYNTAX_OVERRIDE** (const): Public const
- **DOCS_META_TEMPLATEABLE** (const): Public const
- **DOCS_META_TYPE_OVERRIDE** (const): Public const
- **DOCS_META_TYPE_UNIT** (const): Public const
- **LOGICAL_NAME** (const): Public const
- **METADATA** (const): Public const
- **ComponentType** (enum): Public enum
- **fn** (const): Public const
- **is_valid_type** (fn): Public fn

## Code Structure

**Imports/Dependencies**: 2 import statements

## Dependencies and Related Files

No explicit file references found.

## Usage Examples

No usage examples found in file.

## Performance & Security Notes

⚠️ **Security**: File may contain sensitive data references

## Testing

No test information available.

---
*Generated by Repo Book Generator on 2025-11-19T02:19:41.534716*
