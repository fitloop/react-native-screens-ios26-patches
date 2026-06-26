# react-native-screens iOS 26 tab-bar patches

Native (Objective-C++) patches against [`react-native-screens`](https://github.com/software-mansion/react-native-screens) that make iOS 26's **tab-bar minimize behavior** (`tabBarMinimizeBehavior`) and the **bottom accessory** (`NativeTabs.BottomAccessory`) actually work when the tab content is a React Native screen tree.

These were written for and ship in [Fitloop](https://fitloop.app). We're publishing them in case they save someone else the device-only debugging — every failure mode below only reproduces in a Release build on an iOS 26 device.

| | |
|---|---|
| **Target** | `react-native-screens@4.25.2` |
| **Tested with** | React Native 0.85.3, React 19.2, Expo SDK 56, Fabric / New Architecture |
| **Requires** | iOS 26 SDK (the patched code is gated on `@available(iOS 26, *)` and `REACT_NATIVE_VERSION_MINOR`) |
| **License** | MIT — patched regions derive from react-native-screens (© Software Mansion). See [LICENSE](./LICENSE). |

The patch file: [`patches/react-native-screens@4.25.2.patch`](./patches/react-native-screens@4.25.2.patch).

---

## What's broken (and what these fix)

There are two independent failure areas in the same patch. They're shipped together because they touch overlapping files and both are part of getting the iOS 26 tab bar to feel native.

### 1. The tab bar never minimizes (`tabBarMinimizeBehavior`)

UIKit decides whether to minimize the tab bar by asking the selected tab's view controller for its bottom-edge **content scroll view**, then tracking that scroll view. UIKit's automatic detection (`-contentScrollViewForEdge:`) walks a narrow first-descendant chain and **cannot reach a `UIScrollView` nested inside a React Native screen tree** — styled wrappers, headers, nested stack navigators, and especially virtualized lists like LegendList / FlashList. So it resolves `nil` and minimize never engages.

It's worse in Release than in dev: UIKit pulls `-contentScrollViewForEdge:` **once, early, and caches the result**. In a Release build that pull happens before the nested list has mounted, caches `nil`, and never re-queries. In dev, render/layout churn forces a re-pull, so it appears to work — which is exactly the trap that makes this device-and-Release-only.

**The fix** (`RNSScrollViewFinder`, `RNSScreen.mm`, `RNSTabsScreenViewController.mm`):

- A bounded **breadth-first search** (`+findScrollViewBreadthFirstFrom:`) for the first vertically-scrollable `UIScrollView` descendant. It descends through real RN view trees that the upstream first-descendant walk misses. Horizontal-only scrollers (carousels) are skipped so the tab bar tracks vertical scrolling; the search is capped at 2000 visited views so a pathological tree can't hang the main thread.
- Used as a **fallback** from `-contentScrollViewForEdge:` — only when `super` returns `nil`, and **only for the bottom edge**, so top-edge / navigation-bar behaviors are untouched.
- Critically, the controller also **actively (re)registers** the resolved scroll view via `-setContentScrollView:forEdge:` (`-updateTabBarObservedContentScrollViewIfNeeded`), instead of relying only on UIKit's one-shot cached pull. It re-runs on `viewDidAppear`, on `didMoveToParentViewController:`, and on first `viewDidLayoutSubviews` — so a list that mounts late still registers. A weak reference dedupes so the BFS is skipped once a scroll view is already registered.

### 2. The bottom accessory freezes / eats touches after a full-screen cover

`NativeTabs.BottomAccessory` (the iOS 26 pill above the tab bar — Fitloop uses it as a "minimized workout" control) has several lifecycle bugs that show up once you push a full-screen screen over the tab bar and come back, or when the accessory morphs between its **regular** and **inline** placements.

**The fixes** (`RNSTabsBottomAccessoryComponentView.mm`, `RNSTabsBottomAccessoryHelper.mm`):

- **Recreate the helper + shadow proxy on window re-entry.** Leaving the window (e.g. a full-screen push covering the tab bar) nils the helper and shadow-state proxy, but upstream never recreated them on re-attach — `registerForAccessoryFrameChanges` was messaged at `nil`, so trait/frame callbacks and content switching were permanently dead afterward and the accessory froze on whichever copy was last visible. The patch recreates both on `didMoveToWindow` when re-attaching.
- **Lighter teardown that preserves Fabric state.** Instead of a full `[self invalidate]` on detach, only the helper and shadow proxy are torn down; the Fabric `_state` is kept alive across detach/reattach (only RN can re-deliver it, via `updateState` on a new commit). True unmount still fully invalidates via the host component view.
- **Switch regular↔inline content with `hidden`, not `layer.opacity`.** Upstream toggled `layer.opacity`, but RN's `invalidateLayer` resets `layer.opacity` from props on arbitrary commits — re-showing the off-environment view, which is `absoluteFill`-stacked **on top** of the active one and therefore swallows every touch via hit-testing. `hidden` is never touched by `invalidateLayer` and is excluded from hit-testing. The swap is applied to whichever views are currently registered (messages to `nil` are no-ops), fixing the both-must-be-registered early-return too.
- **Re-evaluate visibility on every wrapper-frame change (KVO).** The one-shot `UITraitTabAccessoryEnvironment` callback is occasionally missed during the minimize morph, leaving the wrong copy visible. The wrapper frame changes on every regular↔inline move, so the patch re-runs the visibility check there as well, which fires reliably on each transition and self-corrects.

The content swap is a deliberate **instant snap, not animated**: the app renders identical content in both copies (one adaptive layout), so the swap is invisible — whereas a fade overlapping UIKit's container morph and RN's async re-layout reads as a flicker.

---

## Applying the patch

### pnpm (what Fitloop uses)

1. Copy the patch into your project's `patches/` directory.
2. Reference it in `pnpm-workspace.yaml` (or `package.json` for non-workspace setups):

   ```yaml
   patchedDependencies:
     react-native-screens: "patches/react-native-screens@4.25.2.patch"
   ```

3. `pnpm install` to apply.

### patch-package / yarn / npm

The file is a standard `git diff`. With [`patch-package`](https://github.com/ds300/patch-package), rename it to `react-native-screens+4.25.2.patch`, drop it in `patches/`, and run `npx patch-package` (or wire it into your `postinstall`).

### ⚠️ Expo SDK 56 release builds silently drop native patches

If you're on Expo SDK 56, the prebuilt **XCFrameworks** linked in Release builds will **silently drop every native patch** — the patch applies to source, works in dev, and then vanishes in your Release build. To force RN + autolinked modules to build from source so the patch survives, set in your config plugin / `app.config`:

```ts
ios: {
  // expo-build-properties (or the equivalent in your prebuild config)
  usePrecompiledModules: false,
  buildReactNativeFromSource: true,
}
```

Builds are slower, but the patched `.mm` files are actually compiled. (There's no per-package opt-out.)

---

## Version compatibility

These hunks are pinned to the exact line context of `react-native-screens@4.25.2`. On a different version the patch may not apply cleanly — the *approach* (BFS content-scroll-view fallback + active registration; `hidden`-based content switching; recreate-on-reattach) ports forward, but you'll likely need to re-anchor the hunks. The native APIs are gated on `@available(iOS 26, *)` and `REACT_NATIVE_VERSION_MINOR`, so older RN / older iOS SDKs compile these out.

These are **interim** workarounds against the current state of upstream `react-native-screens`; the long-term fix belongs upstream. Issues and PRs to react-native-screens improving iOS 26 tab-bar minimize / bottom-accessory support are the real home for this — treat this repo as a stopgap.

## Contributing

These ship as-is from a production app. Issues are welcome if a hunk fails to apply on a version near 4.25.2 or you've ported it forward — but the canonical place to land real fixes is [`software-mansion/react-native-screens`](https://github.com/software-mansion/react-native-screens).
