# asset-nexus

Framework for verifying asset resolution, cryptographic integrity, and modular workflow hooks in development environments.

## Overview

Asset-Nexus is a specialized framework designed to provide robust management over digital asset workflows, focusing on three key pillars:
1. **Asset Resolution Verification:** Ensuring that asset paths and dependencies are correctly resolved within the development environment.
2. **Cryptographic Integrity:** Implementing mechanisms to verify the integrity and authenticity of assets during the pipeline.
3. **Modular Workflow Hooks:** Providing hooks that allow integration into customizable, modular development processes.

It serves as a versatile system bridging different operational layers—utilizing backend configurations (TOML), module processing (Rust/Cargo structure implicit, Node utilities), and rigorous testing to ensure environment reliability.

## Features

*   **Asset Integrity Checks:** Verifies the cryptographic integrity of imported or generated assets.
*   **Modular Workflow:** Features customizable hooks for structuring asset resolution and deployment workflows.
*   **Dependency Resolution Logic:** Core logic for resolving complex asset dependencies using centralized module resolution.
*   **Network Operation Hooks:** Specialized modules for downloading and verifying network assets.
*   **Development Setup Utilities:** Tools for bootstrapping the development environment and applying specific build rules.
*   **Comprehensive Testing:** Extensive unit and integration tests to validate functionality related to cryptography, hooks, error handling, and module interactions.
*   **Configuration Driven:** Reliance on manifest files (`rules_manifest.toml`) and settings configuration for adaptable workflow definitions.

## Installation

Installation requires setting up the necessary environment, dependencies, and configuration files. Due to the multi- language nature of the system, prerequisites for Go/Rust compilation (implied by `Cargo.toml`), Node runtime requirements, and manifest files must be met.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/hsignet927/asset-nexus.git
   cd asset-nexus
   ```

2. **Configure Environment:** Populate the required configuration files:
   *   Configure runtime settings in `supabase_config.toml`.
   *   Define asset resolution and build rules in `rules_manifest.toml`.

3. **Compile Dependencies (If applicable):** Execute commands to build core components using Rust/Cargo if those components drive the performance or core integrity checks.

## Getting Started

To integrate asset-nexus into your development workflow, utilize the provided hook modules:

1. **Define Asset Loader Hooks:** Utilize modules under `src/utils/asset_loader_hook.js` to integrate asset retrieval operations.
2. **Apply Network Operations:** Implement asset integrity and verification via modules in `src/network/download_verify.js` and `src/network/proxy_apply.js`.
3. **Process Modules:** Leverage the core `src/core/module_resolution.js` to handle the structure and dependency solving of the asset system.

### Development & Testing

All internal logic and framework interactions are rigorously tested. Ensure all tests are run to guarantee the integrity verification (e.g., by running tests on `tests/*.js` files).

For running specialized functional tests:
*   Run tests related to cryptographic handling via `tests/crypto_test.js`.
*   Run tests related to Fastify API handling and error management via `tests/fastify_errors_test.js` and `tests/fastify_test.js`.
*   Execute verification workflows using the handler tests, such as `tests/grep_handler_test.js`.