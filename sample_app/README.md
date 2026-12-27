<!-- nuclear:readme -->
# sample_app

Every feature of NuclearLang and Synapsis in one mobile app, in the Chernobyl theme.

A Synapsis project of the `mobile` platform, written in NuclearLang (`.nuc`) and built with the `flutter`
dialect (flutter → dart) into `build/`, which is never edited by hand.

## Run and test

- Run on a device or an emulator: `nuclear run` (`nuclear devices` lists them)
- Tests: `nuclear test`
- Check and analyze: `nuclear check`, `nuclear analyze`
- Release APK: `nuclear build apk` (`build/app/build/app/outputs/flutter-apk/app-release.apk`)

## What it has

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
<!-- /nuclear:readme -->
