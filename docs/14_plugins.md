# Plugins and Extensibility

## Plugin goals
- Allow optional features without bloating core.
- Encourage community contributions.

## Plugin interface (concept)
A plugin can provide:
- templates
- CLI subcommands
- codegen hooks
- validators

## Example plugin types
- Redis cache plugin
- Celery jobs plugin
- S3 storage plugin
- Observability plugin (OpenTelemetry)

## Hook points
- `before_render(ir)`
- `after_render(files)`
- `before_write(plan)`
- `after_write(report)`
