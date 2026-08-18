# One UI Theme for Home Assistant

<p align="center">
  <img src="assets/logo.png" width="180" alt="One UI Theme abstract layered-surface logo">
</p>

A community-created Home Assistant theme inspired by Samsung One UI. It brings
an AMOLED-friendly dark mode, a clean neutral light mode, Samsung-blue active
states, rounded surfaces, restrained shadows, and consistent semantic colors
to the standard Home Assistant frontend.

This project is not affiliated with, sponsored by, or endorsed by Samsung.
Samsung and One UI are trademarks of their respective owner.

## Highlights

- Light and dark modes in one theme
- AMOLED-black dark canvas with charcoal surface hierarchy
- Samsung-blue navigation, switches, sliders, focus, and action states
- Rounded cards, dialogs, controls, and sidebar selection
- Current Home Assistant semantic color and component variables
- Theme YAML only: no card-mod, custom cards, JavaScript, or integrations

## Screenshots

Real Home Assistant screenshots for the light and dark variants are still
needed. No suitable captures of this theme were available locally, and this
project does not use fabricated dashboard screenshots.

- [ ] Add `assets/screenshots/light.png`
- [ ] Add `assets/screenshots/dark.png`

## Install with HACS

This repository is ready to add as a HACS custom Theme repository:

1. Open **HACS** in Home Assistant.
2. Open the menu and choose **Custom repositories**.
3. Add this repository URL and select **Theme** as the category.
4. Download **One UI Theme**.
5. Reload themes, then select **One UI** from your Home Assistant profile.

The repository has not been submitted to the HACS default repository list.

## Manual installation

1. Copy [`themes/oneui.yaml`](themes/oneui.yaml) to
   `/config/themes/oneui.yaml`.
2. Enable themes in `configuration.yaml`:

   ```yaml
   frontend:
     themes: !include_dir_merge_named themes/
   ```

3. Open **Developer tools > YAML** and run **Reload themes**. Restart Home
   Assistant if the reload action is unavailable.
4. Open your user profile, select **One UI**, and choose Auto, Light, or Dark
   mode.

See [the detailed theme documentation](themes/README.md) for design notes,
compatibility details, and theme-only limitations.

## Scope

This project intentionally uses only normal Home Assistant theme variables.
Exact One UI component layouts, per-card spacing, icon replacement, mobile
bottom navigation, and component-specific styling are outside the reach of
theme YAML alone.

No proprietary Samsung fonts or assets are bundled. The theme requests One UI
font names when locally available and otherwise falls back to Roboto and Arial.

## References

- [Samsung One UI Design Kit](https://www.figma.com/community/file/1456035621603784201/one-ui-design-kit)
- [Home Assistant frontend themes](https://www.home-assistant.io/integrations/frontend/#defining-themes)
- [HACS theme repository structure](https://hacs.xyz/docs/publish/theme/)

## License

Released under the [MIT License](LICENSE).
