# Velox Config Plugin

Velox Config helps users understand, review, troubleshoot, and create Velox configuration.

## Included

- `skills/velox-config/` - the Velox Config skill.
- `skills/velox-install/` - prepare first-install answers and deploy a compatible Velox release on Windows.
- `.app.json` - references ChatGPT's GitHub connector.
- `.codex-plugin/plugin.json` - native plugin metadata.

## GitHub usage

The skill uses the connected account for configuration research and knowledge contributions.

- `VeloxEDI/velox-ai-info` supplies shared Velox product knowledge.
- A user may optionally designate one customer configuration repository as customer-specific context.
- Agents maintain customer notes under the designated environment's `kb/` and submit public-safe shared findings through a matching or new pull request.
- Newly generated Velox configuration is returned as `.CFG` files for manual import into Velox.

Each user connects their own GitHub account and retains their own repository permissions.
