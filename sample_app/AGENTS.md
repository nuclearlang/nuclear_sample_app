# sample_app

Every feature of NuclearLang and Synapsis in one mobile app, in the Chernobyl theme.

## Stack

- A Synapsis project of the `mobile` platform, written in NuclearLang (`.nuc`), built with the `flutter`
  dialect (flutter → dart). The target code is generated in `build/`: never edited by hand.
- Infrastructure: TODO(user): cloud, databases, queues, CI/CD.

## Commands

- Check (after every change): `nuclear check --json`
- Format: `nuclear fmt .`
- Build: `nuclear build`
- Run: `nuclear run`
- A device in its own window: `nuclear device`
- Tests: `nuclear test`
- Analyze the generated app: `nuclear analyze`
- Every command of the project: `nuclear help`

## Structure

- `config.nuc`: the project's manifest: its platform, dialect, name and libraries.
- `main.nuc`: the app's entry.
- `components/`: the components: each with its facade, its domain (use cases, models), its data and its views.
- `config/`: the app's connections and services.
- `integration_test/`: the integration tests, on a device.
- `shared/`: what every component uses (widgets, events, guards...).
- `test/`: the tests, written in Nuclear.
- `build/`: the generated project: never edited, rebuilt from the `.nuc` files.
- `docs/`: the context documents (the map below).

## Rules

- Never commit secrets.
- Before building a feature, read or write its spec in `docs/04-specs/`.
- A structural decision (a library, a pattern, infrastructure) is an ADR in `docs/03-adr/`.
- A changed API or contract updates `docs/02-architecture/integrations.md`.
- What is not documented and cannot be read from the code is asked, never invented.
- Nuclear itself is never written in `docs/`: the MCP server answers it (the NuclearLang section below); `docs/`
  holds this project's architecture and what is only its own (`docs/README.md`).
- A change is done when its tests pass and the documents it touches say it, in the same change.

## Documents (read by task)

| You need | Read |
|---|---|
| The business and the domain | `docs/00-context/` |
| The product's requirements | `docs/01-product/prd.md` |
| The architecture and dependencies | `docs/02-architecture/` |
| Why something was decided | `docs/03-adr/README.md` |
| The work in progress | `docs/04-specs/README.md` |
| Code and test conventions | `docs/05-standards/` |
| Deploying or operating | `docs/06-runbooks/` |

<!-- nuclearlang -->
## NuclearLang

This project is written in NuclearLang (`.nuc`), dialect `flutter`. Its syntax is not TypeScript, Dart nor Python,
and nothing about it is in your training: learn it from the installation, never from guesses or other folders.

- The `nuclear` MCP server is your oracle: ask it before you open a file. Call `start_build` before any change (the
  plan of the request), `rules(platform, kinds)` before writing each kind, `manual(topic)` for the rest; this
  project's map (its components, their pieces by kind and file, the generators) is `tool_run("gen_inspect")`.
  Without it: `nuclear help start`, `nuclear help atlas`.
- This project's `docs/` hold only what is its own: its architecture (its components' layers, for example
  presentation, domain and data, and where each piece goes), its business, its decisions, its conventions. Never
  copy Nuclear into them: the oracle answers it for the installed version.
- Size each request first (`nuclear help task-size`): small (≤ 3 files, ≤ 100 lines) and medium (≤ 10 files,
  ≤ 400 lines) without a new feature are yours to do; a new feature, more, or several specs: propose Nuclear Builder
  with your count, and let the user decide.
- This project's own documents (`docs/README.md`) win over the default way of documenting (`nuclear help context-docs`).
- Before writing code, read the sheet: `nuclear spec --brief --dialect flutter`.
- After each change: `nuclear check --json` must report no errors; fix exactly what each error says (most carry a `fix`).
- Look up instead of guessing: an API `nuclear defs show <Name> --dialect flutter`; a kind or decorator
  `nuclear help <word> --dialect flutter` (all: `nuclear help words --dialect flutter`); a topic `nuclear help <topic>`.
- Create each piece with `nuclear make ...` (`nuclear help`); after `nuclear check`, run `nuclear analyze` and, with tests, `nuclear test`.
- A library the project does not have (npm, PyPI, pub.dev): `nuclear add <package>` installs it and generates its type definitions; then use its names (they are imported for you). Never install it by hand in `build/`.
- Never edit generated code (`build/`): change the `.nuc` files.
- Make it with the tools: `nuclear gen`, `nuclear make`, the MCP server, `nuclear add` for a library. Never write
  target code for a feature; when a tool cannot do something, say so instead of working around it.
- A project of another technology is migrated by reading it and rewriting it in Nuclear with the tools (MCP
  `migration_inspect`, then `start_build` with the plan `migrate-project`), never line by line.
- Never change Nuclear (the compiler, a dialect, a template, a runtime, the installation): a limit is reported, not
  patched. The installation is sealed and a changed one builds nothing (N0226).
<!-- /nuclearlang -->
