# Architecture

## Components
1. **Code Generator Core**
   - Reads user intent (CLI flags / config file).
   - Reads models and metadata.
   - Renders Jinja templates to produce code artifacts.
   - Maintains a state file for safe regeneration.

2. **Template System**
   - Built-in templates shipped with the tool.
   - User override templates (per-project) supported.
   - Versioned templates to avoid breaking changes unexpectedly.

3. **State & Change Detection**
   - Stores generation metadata under `.codeflow/` in the target project.
   - Tracks:
     - generated files,
     - template versions,
     - model snapshot,
     - checksums (optional),
     - “manual edit zones” markers.

4. **Integrations Layer**
   - Pluggable modules: auth, webhooks, background jobs, stored procedures.
   - Plugins can register templates + codegen hooks.

## Data flow (high-level)
User runs a command → generator builds an internal representation (IR) of models → templates render → files written → state updated.

## Modularity contract
- Core generator should not hardcode project specifics.
- Features attach via interfaces:
  - `Module` (auth/webhooks/tasks)
  - `Plugin` (third-party optional)
  - `TemplatePack` (folder of Jinja templates)

## Safety model for regeneration
Generated code should be updated without overwriting business logic by following:
- **Generated-only files**: always safe to rewrite
- **Hybrid files**: preserve manual regions using markers
- **Manual files**: never touched by generator
