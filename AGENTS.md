Load the official incident.io plugin's `extensions` skill before doing anything in this
directory, including editing or writing skills. This is an incident.io plugin: the
skills here sync to incident.io and are followed by its agents.

This file is for people and coding agents editing the repository. It is listed under
`ignore` in `incident.yaml`, so it is not synced with the plugin. incident.io's agents
still read it wherever the repository is connected as a code source.

Rules for this tree:

- **Editing or creating a skill under `skills/`**: load the official plugin's
  `skill-authoring` skill first and follow it.
- **Editing `architecture/`**: load the official plugin's `architecture` skill first.
- **Write every file as the platform team's own operational content about production**,
  in the present tense. Agents read all of it, this file included. The plugin's
  registered name, `storefront-ops`, is what agents and the Extensions page show.
- Update the skills table and the connections table in `README.md` in the same change
  as any skill that adds a dependency.
