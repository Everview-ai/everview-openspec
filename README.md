# Everview preset for OpenSpec

This preset connects each OpenSpec change to the work item it belongs to in [Everview](https://everview.ai). It uses
OpenSpec's built-in `spec-driven` schema and changes none of its artifacts.

## What it adds

Three [lifecycle actions](https://github.com/Fission-AI/OpenSpec/blob/main/docs-lab/customize/lifecycle-actions.md).
They are instructions your agent follows at a checkpoint. OpenSpec runs nothing itself.

| Action | When | Mode | What your agent does |
|---|---|---|---|
| `everview-bind` | After a change is created | `auto` | Writes the work item's key into the change's `.openspec.yaml` |
| `everview-readiness` | Before implementation starts | `suggest` | Compares the change's requirements with the work item's acceptance criteria and open questions, and lists what does not line up |
| `everview-report` | After the change is archived | `suggest` | Adds one line to the work item's memory saying where the archived change is |

## What it writes to your repository

One key in the change's `.openspec.yaml`, and nothing else:

```yaml
preset: everview
created: 2026-12-24
x-everview:
  item: EV-88
```

`x-everview` is an OpenSpec extension key. OpenSpec does not read it, `openspec validate --strict` passes with it, and
it moves with the change when the change is archived.

## Without Everview

The preset works in a project that does not use Everview. `everview-bind` writes the key when you give your agent a
work item key, and skips when you give none. The other two actions skip when your agent has no Everview tools.

With Everview connected to the repository, the key is what links the change to its work item. A change without the key can
still be linked by its pull request or by a person.

## Link it

**Your team has its own `schema:`?** Do not add the preset: it replaces your schema for new changes. Copy the
`lifecycle:` block of [`presets/everview.yaml`](presets/everview.yaml) into your own `openspec/config.yaml` instead. The
three actions work the same and your schema stays; `openspec lifecycle actions` lists them. Using it beside another
preset is not tested.

Read the preset before you link it: your agent follows its instructions, and runs `everview-bind` without asking.

```bash
openspec preset add everview https://github.com/Everview-ai/everview-openspec
```

Commit `openspec/config.yaml`, so everyone who works in the project gets the same version of the preset.

## Check changes in CI

Lifecycle actions are not checks. To have every change checked on a pull request, add
[`workflows/openspec-validate.yml`](workflows/openspec-validate.yml) to your repository's `.github/workflows/` and pin
the OpenSpec version your team uses.

## Needs

- OpenSpec 2.4.0 or newer for the preset, 2.3.0 or newer for the copied `lifecycle:` block, for everyone who works in the
  project and for its CI. Tried: 2.2.0 (neither), 2.3.0 (lifecycle actions only), 2.4.0 and 2.4.2 (both).
- Node.js 22.20 or newer, as OpenSpec needs.

## License

[MIT](LICENSE)
