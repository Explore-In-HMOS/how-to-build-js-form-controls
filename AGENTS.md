# How to Build JS Form Controls

HarmonyOS smart watch codelab: a one-screen workout log form with a star rating, a search field, an activity `Select`, an embedded 24-hour `TimePicker`, a notes `TextArea` and a "Share GPS Track" toggle. Reset clears the form with a toast; Submit checks that a rating is set and shows a summary dialog through `UIContext.getPromptAction()`. The same form also exists as a legacy JS UI page (`hml`/`css`/`js` with `@system.prompt`), which the Stage model build does not use. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model (`apiType: "stageMode"`), MVVM with an `@Observed`/`@Track` view model |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); hvigor model 6.0.1 |
| Kits | ArkUI (`PromptAction`, `UIContext`), Basic Services Kit (`BusinessError`), Performance Analysis Kit (`hilog`) |
| Permissions | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Only page: composes the form controls inside `WearableForm`, binds them to `WorkoutViewModel` |
| `entry/src/main/ets/viewmodel/WorkoutViewModel.ets` | Form state, `resetForm` (toast), `submitForm` (rating check, summary `showDialog`) |
| `entry/src/main/ets/components/WearableForm.ets` | `Scroll` container with a `@BuilderParam` body and Reset/Submit buttons |
| `entry/src/main/ets/components/WearableRating.ets`, `WearableSelect.ets`, `WearablePicker.ets`, `WearableTextArea.ets`, `WearableToggle.ets` | Reusable controls with `@Prop` value and change callback |
| `entry/src/main/ets/components/WearableSearch.ets`, `model/WorkoutModel.ets` | Not used by `Index.ets` (the page uses a plain `Search`) |
| `entry/src/main/js/MainAbility/pages/index/` | Legacy JS UI version of the same form (`index.hml`, `index.css`, `index.js`) |
| `entry/src/main/config.json` | FA-model config for the JS version; ignored by the Stage build, which reads `module.json5` |

## Gotchas

- Only the ArkTS page ships: `EntryAbility` loads `pages/Index` and `main_pages.json` lists only that page. Changes to `js/` or `config.json` have no effect on the built HAP.
- The view model needs `setUIContext` (called in `aboutToAppear`) before toasts or dialogs work.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
