# GolfGPSRangeFinder

HarmonyOS smart watch golf app. A starter screen leads to "Nearby Golf Clubs", an `ArcList` of seven built-in clubs sorted by GPS distance from the watch; a club opens a detail page (club, contact and course info) and "Start Round" opens the round screen with a stroke counter per hole, distance in metres, par, average strokes and compass direction to the hole, and "Next Hole" up to 18. All club and hole data are mock data in the view models; Location Kit supplies the user's position. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch); also declares phone, tablet and HarmonyOS PC, `deviceTypes: ["phone", "tablet", "2in1", "wearable"]`; the UI is built for the round watch screen |
| Language | ArkTS with ArkUI (`@Component`, `@Observed` view models), Stage model, `Navigation` with a `Pages` builder |
| SDK | Target HarmonyOS 5.1.0(18), compatible 5.0.5(17) (`build-profile.json5`) |
| Kits | Location Kit (`geoLocationManager.getCurrentLocation`), Crypto Architecture Kit (`cryptoFramework.createRandom` for mock hole data), ArkUI (`ArcList`, `ArcButton`), Basic Services Kit |
| Permissions | `ohos.permission.INTERNET`, `ohos.permission.LOCATION`, `ohos.permission.APPROXIMATELY_LOCATION`; location is requested in `EntryAbility` |
| Tested on | Huawei Watch 5 |

## Layout

Sources are under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `pages/Index.ets` | Entry page: `Navigation` host; owns the three view models and pushes `StarterView` |
| `pages/StarterView.ets`, `HomeView.ets`, `ClubDetailView.ets`, `RoundView.ets` | Start, club list, club detail, round screens (`NavDestination`s) |
| `viewmodel/HomeViewModel.ets` | Mock club list, distances from the current location (falls back to mock data with distance 0 if location fails) |
| `viewmodel/ClubDetailViewModel.ets` | Fills placeholder address, phone, holes, par and rating |
| `viewmodel/RoundViewModel.ets` | 18 random holes near a fixed base point (41.0960, 29.0223), strokes, score card, distance and bearing |
| `service/LocationService.ets` | Single location request and haversine distance |
| `util/GeoUtils.ets` | Bearing and compass direction |
| `model/` | `GolfClub`, `ClubDetail`, `GolfHole` |

## Before it runs

- No API or backend: clubs and holes are hard-coded. Real course data would replace `HomeViewModel` and `RoundViewModel.generateMockHoles`.
- Hole distances are only meaningful near the base point in `RoundViewModel.ets`, since holes are generated around it.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch with location on. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
