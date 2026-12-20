# How to use HdsListItemCard

HarmonyOS smart watch catalog of the UI Design Kit `HdsListItemCard` component. One scrolling `List` shows 25 cards, each in its own component, covering every prefix and suffix variant: prefix image, icon, badge, switch, toggle button, button and custom builder; suffix image, text, loading progress, radio, checkbox, switch, arrow, badge, button, icon, sub icon, select, toggle button, badge and arrow, text and arrow, arrow icon text and custom builder; plus one card with both prefix and suffix. Several items show a toast on click. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`) |
| Kits | UI Design Kit (`HdsListItemCard` and the `Prefix*`/`Suffix*` item classes), ArkUI (`TextModifier`, `ImageModifier`, `SymbolGlyphModifier`, `promptAction`) |
| SysCaps | `entry/src/main/syscap.json` adds `SystemCapability.UIDesign.HDSComponent.Core`, `HDSComponent.Full`, `HDSPattern.Standard` |
| Permissions | None |
| Bundle name | `com.hmosdemos.wearable.how_to_use_hds_list_item_card` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Header row and the `List` that stacks every item component |
| `entry/src/main/ets/items/Prefix*Item.ets` | One `ListItem` + `HdsListItemCard` per prefix variant |
| `entry/src/main/ets/items/Suffix*Item.ets` | One per suffix variant |
| `entry/src/main/ets/items/SuffixAndPrefixItem.ets` | Card with both a prefix image and a suffix text-and-arrow |
| `entry/src/main/syscap.json` | Declares the UI Design syscaps for the wearable build |

## Adding a variant

- Create `entry/src/main/ets/items/<Name>Item.ets` exporting a `@Component` struct whose `build()` returns one `ListItem` with an `HdsListItemCard`, then add it to the `List` in `Index.ets`.
- Text styling goes through `TextModifier` (light `#fff5f5f5` on the dark background); keep that for consistency.
- Interactive suffixes keep their state in `@State` on the item component (see `SuffixSwitchItem.ets`).

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch with API 20 or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
