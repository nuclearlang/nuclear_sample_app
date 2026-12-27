# Nuclear Sample

One mobile app that shows what [NuclearLang](https://github.com/nuclearlang/nuclearlang) and its framework, Synapsis,
can do. Everything here is `.nuc`: the Flutter app is generated. It wears the Chernobyl theme of the language's editors.

| Home | Widgets | Async | Notifications |
|---|---|---|---|
| ![Home](docs/screenshots/home.png) | ![Widgets](docs/screenshots/gallery.png) | ![Async](docs/screenshots/lab.png) | ![Notifications](docs/screenshots/alerts.png) |

| API and cache | Logbook | Control | Architecture |
|---|---|---|---|
| ![API](docs/screenshots/characters.png) | ![Logbook](docs/screenshots/logbook.png) | ![Control](docs/screenshots/control.png) | ![Architecture](docs/screenshots/architecture.png) |

## Run it

```sh
git clone https://github.com/nuclearlang/nuclear_sample_app
cd nuclear_sample_app/sample_app
nuclear check
nuclear run
```

## Where each feature is

| Feature | In the app | In the code |
|---|---|---|
| Theme, custom painter, animation | everywhere | `shared/theme/chernobyl.nuc`, `shared/widgets/reactor_core.nuc` |
| Buttons, inputs, popups, dialogs | Widgets | `components/gallery/` |
| `Result`, `~`, `awaitAll`, `yield` streams | Async | `components/lab/` |
| Local notifications: now, scheduled, daily, a route on tap | Alerts | `components/alerts/` |
| HTTP repository, search, copy on the device when offline | Home → API and cache | `components/characters/` |
| Form with rules, encrypted local database | Home → Logbook | `components/logbook/` |
| Session, roles, guard, remote validation | Control | `components/session/`, `shared/guards/` |
| Global events and a global component | Home, "Last event" | `shared/events/`, `shared/components/` |
| Tabs, transitions, splash, 404, denied | navigation | `shared/widgets/main_shell.nuc`, `shared/screens/` |
| English and Spanish, changed live | Control → Language | `assets/i18n/` |
| Use cases, facades, state managers | Home → Architecture | every component |
| Tests: units, states, widgets, mocks | `nuclear test` | `test/` |

The characters come from the public [Rick and Morty API](https://rickandmortyapi.com). The sign-in is a sample: it
checks nothing and sends nothing. Push notifications, Genkit (AI), camera and Bluetooth need accounts or hardware
and are not here.

<!-- nuclear:workspace -->
# nuclear_sample_app

The sample app of NuclearLang and Synapsis: every feature of the mobile platform, in the Chernobyl theme

The projects of this workspace, each with its own README:

## [sample_app](sample_app/README.md) (mobile)

- Run on a device or an emulator: `nuclear run` (`nuclear devices` lists them)
- Tests: `nuclear test`
- Check and analyze: `nuclear check`, `nuclear analyze`
- Release APK: `nuclear build apk` (`build/app/build/app/outputs/flutter-apk/app-release.apk`)
<!-- /nuclear:workspace -->
