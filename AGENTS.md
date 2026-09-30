Load the `incident-io:extensions` skill before doing anything in this directory,
including editing or writing skills. This is an incident.io plugin: the skills here
sync to incident.io and are followed by its agents in real incidents.

Rules for this tree:

- **Editing or creating a skill under `skills/`**: load the official plugin's
  `skill-authoring` skill first. Keep the description the trigger, name the connection
  once and bare tool names after, and give every dependency an absence path.
- **Editing `architecture/`**: load the official plugin's `architecture` skill first.
  Facts about what a system is belong there; skills lean on it rather than repeating it.
- **Never describe the environment as a demo.** Tool output and skill text are read
  verbatim by agents in front of people. Everything here is written as the platform
  team's own operational content, because that is what it stands in for.
- Update the skills table and the connections table in `README.md` in the same change
  as any skill that adds a dependency.
