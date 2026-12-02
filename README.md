# Gmail Shortcuts Plus

![Tile](assets/promo-tile.svg)

## Installation

### Chrome / Edge / Brave / Chromium-based browsers

Available on Chrome Web Store

Click Here
[![Chrome](https://img.shields.io/badge/Chrome-Install-4285F4?logo=google-chrome&logoColor=white)](https://chromewebstore.google.com/detail/gmail-shortcuts-plus/pjnioipkhnbegfikienagebcjemcldil)

### Firefox

Available on Firefox Add-ons

Click Here
[![Firefox](https://img.shields.io/badge/Firefox-Install-FF7139?logo=firefox&logoColor=white)](https://addons.mozilla.org/en-US/firefox/addon/gmail-shortcuts-plus/)

### Microsoft Edge

Available on Microsoft Edge Add-ons

Click Here
[![Edge](https://img.shields.io/badge/Edge-Install-0078D7?logo=microsoft-edge&logoColor=white)](https://microsoftedge.microsoft.com/addons/detail/nkhjhlamnlfjihcgnipbjccdchpoiggn)

## Features

[![Visit Gmail Shortcuts Plus](https://img.shields.io/badge/Website-Visit_Gmail_Shortcuts_Plus-1A73E8?style=for-the-badge&labelColor=202124)](https://gaurav7902.github.io/gmail-shortcuts-plus/)

- **Quick message navigation**: Use Left Arrow for the previous message and Right Arrow for the next message by default.
- **Custom keybindings**: Assign a different unmodified key to previous and next message navigation from the popup.
- **One-click toggle**: Enable or disable navigation without removing the extension.
- **Typing-aware**: Shortcuts are ignored in text fields and editable areas, and when a modifier key is held.
- **Gmail-native navigation**: Uses Gmail's visible, enabled Newer and Older buttons.

## How it works

The content script listens for unmodified key presses while Gmail is open. It ignores repeated key events and events that occur while focus is in an input, text area, or other editable region. When a configured key is pressed, it finds the visible, enabled Newer or Older button in Gmail and clicks it. Key assignments and the enabled state are read from browser-local storage and stay synchronized when changed from the popup.

## Note

> Left Arrow navigates to the previous (Newer) message and Right Arrow to the next (Older) message by default. Shortcuts only run when the corresponding Gmail navigation button is visible and enabled.

## Settings

The popup provides these controls:

- **Activate / Deactivate**: Turn keyboard navigation on or off.
- **Previous email / Next email**: Select a keybinding and press an unmodified key to assign it. The same key cannot be assigned to both actions.
- **Reset keybindings**: Restore Left Arrow and Right Arrow defaults.

Ctrl, Alt, Shift, and Meta combinations are not supported. Press Escape or Tab to cancel key capture.

## Packaging

Run the packaging script from the project root to create `gmail-shortcuts-plus-extension.zip`:

```bash
./generate-extension-zip.sh
```

The archive contains the extension files directly, without an enclosing folder. The website and its assets are not included.

## Privacy

Gmail Shortcuts Plus requests the `storage` permission for its enabled state and keybindings. Its content script only matches `mail.google.com`; the extension does not collect, transmit, or sell personal data and makes no network requests of its own. It has no background service worker. See [the manifest](extension/manifest.json) for the declared permissions and content-script scope.

## Contributing

Contributions are welcome! Feel free to fork, improve, and submit pull requests or raise issues. Please include the browser and Gmail view when reporting a navigation problem.

## Authors

<div align="center">
   <table><tr>
      <td><img src="https://github.com/gaurav7902.png" width="96" style="border-radius:50%; border:3px solid #000;" alt="gaurav7902"></td>
      <td style="padding-left:12px">
         <h3><a href="https://github.com/gaurav7902">gaurav7902</a></h3>
         <p>Maintainer | Open to contributions</p>
         <p><a href="https://github.com/gaurav7902"><img src="https://img.shields.io/badge/Follow-@gaurav7902-0366d6?style=flat-square&logo=github" alt="Follow" /></a></p>
      </td>
   </tr></table>
</div>

## License

[MIT License](LICENSE)
