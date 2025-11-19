# Documentation: lib/vector-config-macros/src/lib.rs

## File Metadata
- **Path**: `lib/vector-config-macros/src/lib.rs`
- **Type**: .rs
- **Size**: 4,344 characters, 113 lines
- **Words**: ~540 words

## Original Source

```rust
#![deny(warnings)]

use proc_macro::TokenStream;

mod ast;
mod attrs;
mod component_name;
mod configurable;
mod configurable_component;

/// Designates a type as being part of a Vector configuration.
///
/// This will automatically derive the `Configurable` trait for the given struct/enum, as
/// well as ensuring that serialization/deserialization (via `serde`) is derived.
///
/// ## Basics
///
/// In its most basic form, this attribute macro can be used to simply derive the aforementioned traits, making it using
/// in any other type also deriving `Configurable`:
///
/// ```no_run
/// use vector_config::configurable_component;
/// use serde;
///
/// /// Batching configurations.
/// #[configurable_component]
/// #[derive(Clone, Debug)]
/// pub struct BatchSettings {
///   // ...
/// }
/// ```
///
/// ## Component-specific modifiers
///
/// Additionally, callers can specify the component type, when being used directly on the top-level configuration object
/// for a component by specifying the component type (`enrichment_table`, `provider`, `sink`,
/// `source`, or `transform`) and the name of the component:
///
/// ```ignore
/// use vector_config::configurable_component;
/// use serde;
///
/// /// Configuration for the `kafka` source.
/// #[configurable_component(source("kafka"))]
/// #[derive(Clone, Debug)]
/// pub struct KafkaSourceConfig {
///   // ...
/// }
/// ```
///
/// This adds special metadata to the generated schema for that type, which indicates that it
/// represents the top-level configuration object as a component of the given type. Additionally,
/// relevant traits and annotations will be added to register the component (using the given name)
/// within Vector, for the purposes of example configuration generation, and so on.
///
/// ## Opting out of automatic derives
///
/// This macro will also derive the `Deserialize` and `Serialize` traits from `serde` automatically, as a way to clean
/// up the derives of a type which is already using `#[configurable_component]`. However, some types employ custom
/// (de)serialization implementations and do not need a standard derivation of those traits. In those cases, callers can
/// mark the type as not needing automatic derivations in a piecemeal fashion with the `no_ser` and/or `no_deser` modifiers:
///
/// ```no_run
/// use vector_config::configurable_component;
///
/// /// Helper type with custom deserialization logic.
/// #[configurable_component(no_deser)]
/// # #[derive(::serde::Deserialize)]
/// pub struct HelperTypeWithCustomDeser {
///   // This type brings its own implementation of `Deserialize` so we simply avoid bringing it in
///   // via `#[configurable_component]` but `Serialize` is still being automatically derived for us.
/// }
///
/// /// Helper type with entirely custom (de)serialization logic.
/// #[configurable_component(no_deser, no_ser)]
/// # #[derive(::serde::Deserialize, ::serde::Serialize)]
/// pub struct HelperTypeWithCustomDeserAndSer {
///   // This type brings its own implementation of `Deserialize` _and_ `Serialize` so we've avoided
///   // having them automatically derived via `#[configurable_component]`.
/// }
/// ```
#[proc_macro_attribute]
pub fn configurable_component(attrs: TokenStream, item: TokenStream) -> TokenStream {
    configurable_component::configurable_component_impl(attrs, item)
}

/// Generates an implementation of the `Configurable` trait for the given container.
///
/// In general, `#[configurable_component]` should be preferred as it ensures the other necessary derives/trait
/// implementations are provided, and offers other features related to describing specific configuration types, etc.
#[proc_macro_derive(Configurable, attributes(configurable))]
pub fn derive_configurable(input: TokenStream) -> TokenStream {
    configurable::derive_configurable_impl(input)
}

/// Generates an implementation of the `NamedComponent` trait for the given container.
#[proc_macro_derive(
    NamedComponent,
    attributes(
        api_component,
        enrichment_table_component,
        global_option_component,
        provider_component,
        secrets_component,
        sink_component,
        source_component,
        transform_component
    )
)]
pub fn derive_component_name(input: TokenStream) -> TokenStream {
    component_name::derive_component_name_impl(input)
}

```

## High-Level Overview

**File Purpose** (from header comments):
![deny(warnings)]

**Rust Source File**

- Contains 4 struct definition(s)
- Contains 3 trait definition(s)
- Contains 3 function(s)
- Uses derive macros

## Detailed Walkthrough

- **BatchSettings** (struct): Public struct
- **KafkaSourceConfig** (struct): Public struct
- **HelperTypeWithCustomDeser** (struct): Public struct
- **HelperTypeWithCustomDeserAndSer** (struct): Public struct
- **configurable_component** (fn): Public fn
- **derive_configurable** (fn): Public fn
- **derive_component_name** (fn): Public fn

## Code Structure

**Imports/Dependencies**: 1 import statements
**Modules**: ast, attrs, component_name, configurable, configurable_component

## Dependencies and Related Files

No explicit file references found.

## Usage Examples


**Code examples found**: 1 example blocks in comments

## Performance & Security Notes

⚠️ **Security**: File may contain sensitive data references

## Testing

No test information available.

---
*Generated by Repo Book Generator on 2025-11-19T02:19:34.786423*
