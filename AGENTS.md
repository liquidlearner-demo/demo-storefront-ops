Load the official incident.io plugin's `extensions` skill before doing anything in this
directory, including editing or writing skills. This is an incident.io plugin: the
skills here sync to incident.io and are followed by its agents.

This file is for people and coding agents editing the repository. It is listed under
`ignore` in `incident.yaml`, so it never reaches the agents that follow the skills.

Rules for this tree:

- **Editing or creating a skill under `skills/`**: load the official plugin's
  `skill-authoring` skill first and follow it.
- **Editing `architecture/`**: load the official plugin's `architecture` skill first.
- **Never describe the environment as a demo, in any synced file.** This plugin is used
  to show Extensions to prospects, and agents read every synced file as the platform
  team's own operational content. The repository name carries `demo-` so nobody
  mistakes it for a product repo; the plugin's registered name, `storefront-ops`, is
  what agents and the Extensions page show.
- Update the skills table and the connections table in `README.md` in the same change
  as any skill that adds a dependency.
