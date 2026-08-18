# One UI theme for Home Assistant

`oneui.yaml` is a theme-only Samsung One UI interpretation for the standard
Home Assistant frontend. It supports light and dark modes and has no card-mod,
custom-card, JavaScript, or dashboard-layout dependency.

## Install and enable

1. Put `oneui.yaml` in Home Assistant's `/config/themes/` directory.
2. Ensure `/config/configuration.yaml` contains:

   ```yaml
   frontend:
     themes: !include_dir_merge_named themes/
   ```

   This repository already has that configuration; no edit is needed here.
3. Open **Developer tools > YAML** and select **Reload themes**. Restart Home
   Assistant if that action is unavailable.
4. Open your user profile and select **One UI** under **Theme**.
5. Choose **Auto**, **Light**, or **Dark** for the profile color mode. Auto
   follows the viewing device.

Refresh the browser or fully reopen the mobile app if cached colors remain.

## Design and compatibility

The palette follows Samsung's neutral focus-block approach: calm large areas,
restrained dividers, a clear text hierarchy, and bright blue reserved for
interaction. Light mode uses `#0381FE`/`#0072DE`; dark mode uses `#3E91FF` on
an AMOLED-black canvas with charcoal cards and a slightly raised dialog layer.

The theme uses current Home Assistant semantic color ramps, `ha-switch-*`,
`ha-slider-*`, tooltip, dialog, and `wa-form-control-*` tokens plus the core
background, text, input, sidebar, and app-header variables that the frontend
still consumes. Nested card controls inherit the One UI palette through their
supported inputs: primary and disabled colors, semantic fills, and shared HA
corner radii. No DOM selectors or CSS injection are used.

The font stack requests `One UI Sans` and `SamsungOne` but bundles no font
files. If neither is locally installed on the viewing device, it falls back to
Roboto and Arial.

## Theme-only limitations

Theme variables cannot restructure components. This phase therefore cannot
reproduce One UI's exact large-title composition, viewing/interaction area
split, per-card padding and layouts, bottom navigation, icon shapes, blurred
quick-panel effects, or component-specific animations. Home Assistant also
forces some narrow mobile dialogs fullscreen, removing their desktop radius.

Several precise visual details are not independently exposed to a root theme:

- Sidebar selection text and icon share one current color token; its rounded
  background is that same color at HA's divider opacity, and its radius is the
  global small radius.
- Card-feature `control-*` values are declared inside the controls themselves,
  so a normal root theme cannot reliably override each nested surface or the
  segmented selector's hard-coded radius.
- The current standard text input uses the card background for its base fill,
  even though hover, disabled, border, focus, and newer form-control colors are
  themeable.
- Tabs expose an active text color and indicator, but not a separate global
  inactive-label color. Component-specific typography and spacing also remain
  fixed even though the global font families and card/dialog type tokens work.

Those details would need a later, separate card-mod, custom-card, or dashboard
layout phase. None are included here.

## References

- [Samsung One UI Design Kit](https://www.figma.com/community/file/1456035621603784201/one-ui-design-kit)
- [Samsung One UI color system](https://developer.samsung.com/one-ui/color/system.html)
- [Samsung One UI theme guidance](https://developer.samsung.com/one-ui/color/theme.html)
- [Home Assistant frontend themes](https://www.home-assistant.io/integrations/frontend/#defining-themes)
- [Home Assistant frontend color variables](https://github.com/home-assistant/frontend/blob/dev/src/resources/theme/color/color.globals.ts)
