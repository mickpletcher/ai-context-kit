# Living project documentation template

Use this opt-in template for a new app, or to adopt the standard in an existing repo. The default PowerShell installer does not install it and its original behavior is unchanged.

- **New repo:** Copy the contents of [project](project/README.md) (including the decision folder) to the target repository root. Fill in the one-page map, requirements and actual validation commands before development. Leave unverified claims marked as planned or unknown.
- **Existing repo:** Ask the agent to map existing documents to these roles. Merge useful content, keep history, create missing roles, and update links. Do not overwrite existing files blindly. If the target excludes an upgrade file through .gitignore, review the rule before changing it.
- **Each task:** Start with [AGENTS.md](project/AGENTS.md) and [PROJECT_MAP.md](project/PROJECT_MAP.md). Be explicit about these files in Microsoft Copilot Cowork; this kit does not assume they are discovered automatically.

## Bootstrap prompt
> Apply the living documentation standard in greenfield, adoption, or maintenance mode as appropriate. Read AGENTS.md and PROJECT_MAP.md first. For this task, inspect only enough of the target repo to map existing documentation roles and confirm paths, commands, and evidence. Preserve existing content and history. Fill the missing roles; keep planned behavior separate from verified behavior. Do not change application code, deploy, or implement proposals. Return the documentation changes, links checked, and what remains unverified.

See [PROJECT-STANDARD.md](project/PROJECT-STANDARD.md) for the upgrade lifecycle and [FUTURE-UPGRADES.md](project/FUTURE-UPGRADES.md) and [COMPLETED-UPGRADES.md](project/COMPLETED-UPGRADES.md) for the two registers.
