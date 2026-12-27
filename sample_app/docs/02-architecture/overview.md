---
status: draft
owner: TODO(user): who owns this document
updated: 2026-12-27
related: []
---
# Architecture

sample_app is a Synapsis project of the `mobile` platform: the business is written in NuclearLang and the
transpiler writes the flutter → dart project in `build/` with the `flutter` dialect. The same `.nuc` builds with every
dialect of the platform. The platform's architecture and the meaning of each kind: `nuclear help mobile` (MCP
`manual`).

## Where each kind of piece goes

The platform's layout (`nuclear help layout --dialect flutter`); `nuclear make` and `nuclear gen` write each
piece there:

| Kind | File |
|---|---|
| `aggregate` | `components/{component}/domain/aggregates/{file}.nuc` |
| `appConfig` | `config/project_config.nuc` |
| `appcomponent` | `components/{component}/{component}_component.nuc` |
| `chat` | `components/{component}/ai/{file}.nuc` |
| `component` | `shared/components/{file}.nuc` |
| `config` | `components/{component}/config/{component}_config.nuc` |
| `converter` | `shared/converters/{file}.nuc` |
| `event` | `shared/events/{file}.nuc` |
| `flow` | `components/{component}/ai/{file}.nuc` |
| `form` | `components/{component}/presentation/{screen}/forms/{file}.nuc` |
| `formmanager` | `components/{component}/presentation/{screen}/managers/{file}.nuc` |
| `guard` | `shared/guards/{file}.nuc` |
| `integration` | `integration_test/{file}.nuc` |
| `knowledge` | `components/{component}/ai/{file}.nuc` |
| `model` | `components/{component}/domain/models/{file}.nuc` |
| `remote` | `components/{component}/data/{file}.nuc` |
| `repository` | `components/{component}/data/{file}.nuc` |
| `service` | `components/{component}/domain/services/{file}.nuc` |
| `stateful` | `components/{component}/presentation/{screen}/{file}.nuc` |
| `stateless` | `components/{component}/presentation/{screen}/{file}.nuc` |
| `statemanager` | `components/{component}/presentation/{screen}/managers/{file}.nuc` |
| `statemodel` | `components/{component}/presentation/{screen}/state_models/{file}.nuc` |
| `tests` | `test/{file}.nuc` |
| `tools` | `components/{component}/ai/{file}.nuc` |
| `usecase` | `components/{component}/domain/usecases/{file}.nuc` |

## Context (C4 level 1)

```mermaid
flowchart LR
  user[User] --> app[sample_app]
  app --> ext[TODO(user): external services]
```

## Containers (C4 level 2)

| Container | Technology | Responsibility | Folder |
|---|---|---|---|
| sample_app | NuclearLang → flutter → dart | TODO(user) | `.` |

## Critical flows

TODO(user): a sequence diagram of each flow that matters.

## Quality attributes and how they are reached

| Attribute | Strategy |
|---|---|
| TODO(user) | |

## Known technical debt

- None yet.

<!-- nuclear:map -->
## The project's map

What the code has, written by `nuclear gen docs` (run it again after a change); the signatures of every declaration
are in the project map `nuclear check` writes.

### Screens

| Route | Screen | Component |
|---|---|---|
| `/alerts` | AlertsScreen | alerts |
| `/alert/:id` | AlertDetailScreen | alerts |
| `/characters` | CharactersScreen | characters |
| `/characters/:id` | CharacterDetailScreen | characters |
| `/gallery` | GalleryScreen | gallery |
| `/architecture` | ArchitectureScreen | home |
| `/` | HomeScreen | home |
| `/lab` | LabScreen | lab |
| `/logbook` | LogbookScreen | logbook |
| `/control` | ControlScreen | session |
| `/login` | LoginScreen | session |
| `/control-room` | ControlRoomScreen | session |
| `/denied` | DeniedScreen |  |
| `/start` | StartScreen |  |

### Components

- `alerts`: appcomponent AlertsComponent; stateless AlertsScreen, AlertDetailScreen; statemanager AlertsManager; statemodel AlertsState; usecase CancelAlertUseCase, CancelAllAlertsUseCase, PendingAlertsUseCase, ScheduleAlertUseCase, ShowAlertUseCase
- `characters`:  statusColor; appcomponent CharactersComponent; model Character, CharacterError, CharacterLocation, CharacterOrigin, CharacterPage, CharacterPageInfo; repository CharacterRepository; stateful CharacterDetailScreen; stateless CharactersScreen, CharacterCard, CharacterImage; statemanager CharactersManager, CharacterManager; statemodel CharactersState, CharacterState; usecase GetCharacter, ListCharacters, SearchCharacters
- `gallery`:  Radiation; stateful GalleryScreen
- `home`: stateless ArchitectureScreen, FeatureCard, HomeScreen
- `lab`:  geiger; appcomponent LabComponent; model LabError, Reading, Scan; service SensorService; stateful GeigerCounter; stateless LabScreen; statemanager LabManager; statemodel LabState; usecase RunExperimentUseCase, ScanSensorsUseCase
- `logbook`: appcomponent LogbookComponent; form EntryForm; formmanager EntryFormManager; model LogbookError, ShiftNote; repository LogbookRepository; stateless LogbookScreen; statemanager LogbookManager; statemodel LogbookState; usecase AddEntryUseCase, ListEntriesUseCase, RemoveEntryUseCase
- `session`: appcomponent SessionComponent; form SignInForm; formmanager SignInFormManager; model Crew, SessionError; stateless ControlScreen, LoginScreen, ControlRoomScreen; statemanager LoginManager; statemodel LoginState; usecase NameAllowedUseCase, SignInUseCase, SignOutUseCase

### Tests

- `test/alerts_test.nuc`: AlertsTest
- `test/characters_test.nuc`: CharactersTest
- `test/lab_test.nuc`: LabTest
- `test/logbook_test.nuc`: LogbookTest
- `test/screens_test.nuc`: ScreensTest
- `test/session_test.nuc`: SessionTest
<!-- /nuclear:map -->
