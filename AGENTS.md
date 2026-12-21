# How To Swipe to Delete

SportWatch codelab for the swipe gesture on list rows. One page shows a list of ten numbered rows; swiping a row left reveals a red round delete icon next to it, swiping right hides it again. The sample stops at revealing the icon: tapping it does nothing and no row is removed. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS, compatible 4.0.0(10), target 6.0.1(21) (`build-profile.json5`) |
| System modules | None imported. UI only: `list`, `list-item` and the `swipe` event |
| Permissions | None |
| Supported devices (README) | Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, ability, page list |
| `entry/src/main/js/MainAbility/pages/index/index.js` | Row data (`arr`), open state per row (`menuOpen`) and `openCloseMenu(index, event)` |
| `entry/src/main/js/MainAbility/pages/index/index.hml`, `index.css` | List, swipe binding, delete icon and styles |
| `entry/src/main/js/MainAbility/common/delete_white.png` | Delete icon |

## How the swipe works

- `@swipe="openCloseMenu(index)"` sits on `.main_content`; the framework appends the event, so the handler reads `event.direction` (`left` opens, `right` closes).
- `menuOpen` is parallel to `arr` and is matched by index. If you add real deletion, remove the same index from both arrays.
- To delete, add a click handler to `.del_div`; it has none today.
- The empty first item and the 15% high last item are spacers for the round screen, not data.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later and let it sync.
2. `signingConfigs` in `build-profile.json5` is empty. Set up signing in DevEco Studio before installing on a watch: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. The page uses no device API, so the Previewer or the emulator is enough for UI work.

## Conventions

- Lite JS only: no `@kit.*` imports and no ArkUI components. Use `@system.*` modules for device features.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Titles of how-to repos use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
