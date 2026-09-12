# About the author

<img src="../assets/ciprian-stefan-plesca.jpg" alt="Ciprian Ștefan Pleșca" width="220" />

## Ciprian Ștefan Pleșca

**Independent researcher · Author and designer of the `security-core-ffi` architecture/code**
**Contact:** contact@agentflow-enterprise.com

Ciprian Ștefan Pleșca is the author and architecture designer behind `security-core-ffi`, an authenticated encryption core written in Rust and exposed through a stable FFI interface, designed to be consumed identically from C++, Python, Node.js, and other languages capable of linking a C dynamic library.

This document — the extended project documentation — reflects a central concern of the author: a clear separation between security logic (which must be written once, correctly, in a memory-safe language) and the integration layers specific to each language or platform (which should never reimplement cryptographic primitives). This design philosophy — minimal trusted core, interchangeable consumers — is documented in detail on the [Architecture](Architecture.md) page.

### Contributions to this project

- Designing the `extern "C"` contract between the Rust core and the consuming languages.
- Defining the lifecycle of the security context (`init` → `encrypt`/`decrypt` → `free`).
- Writing and structuring the technical documentation published in this wiki, aimed both at technical readers integrating the library and at readers interested in the architectural decisions behind it.

### Contact and collaboration

For technical questions about the project, collaboration proposals, or feedback on the documentation, the author can be reached at:

**contact@agentflow-enterprise.com**

To report a security vulnerability, follow the procedure described in `SECURITY.md`, through the private reporting channel (GitHub Security Advisories), rather than through direct contact or public channels.

---

*This page is part of the public documentation of the `security-core-ffi` project and is maintained alongside the rest of the wiki.*
