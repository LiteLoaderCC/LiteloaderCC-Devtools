<h1 align="center">DevTools on F12</h1>

<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

<p align="center">
  <img src="icon.svg" width="180" height="180" alt="DevTools on F12">
</p>

<p align="center"><strong>Press F12 to open DevTools in a separate window for the current Claude view.</strong></p>

<p align="center">
  <a href="#installation">Installation</a> ·
  <a href="#shortcuts">Shortcuts</a> ·
  <a href="#troubleshooting">Troubleshooting</a> ·
  <a href="#releases">Releases</a> ·
  <a href="#license">License</a>
</p>

An official [LiteLoaderCC](https://github.com/LiteLoaderCC/LiteloaderCC) plugin, maintained by the LiteLoaderCC organization. This project is not affiliated with Anthropic.

## Installation

1. Make sure LiteLoaderCC is installed and enabled in Claude Desktop.
2. Download the plugin ZIP from [GitHub Releases](https://github.com/LiteLoaderCC/LiteloaderCC-Devtools/releases) and extract it.
3. Move the entire `devtools-plugin` folder into the plugins directory for your platform, then restart Claude.

| Platform | Default plugins directory |
| --- | --- |
| Windows | `%APPDATA%\LiteLoaderCC\plugins\` |
| macOS | `~/Library/Application Support/LiteLoaderCC/plugins/` |

For updates, open **Claude Settings → LiteLoaderCC**.

## Shortcuts

| Platform | Primary | Alternative |
| --- | --- | --- |
| Windows | <kbd>F12</kbd> | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>I</kbd> |
| macOS | <kbd>F12</kbd> | <kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>I</kbd> |

Click the Claude view you want to inspect, then press either shortcut. To close DevTools, return to the same Claude view and press the shortcut again, or close the DevTools window directly. The shortcuts do not fire while DevTools has focus.

Under **Claude Settings → LiteLoaderCC → DevTools on F12**, you can turn each shortcut on or off independently. Changes take effect immediately.

## Troubleshooting

The plugin handles `before-input-event` in the main process for the `webContents` receiving keyboard input. This does not depend on the page’s `contextIsolation` or `sandbox` settings.

- **DevTools won’t open:** Windows or views created with `devTools: false` cannot open DevTools. The log shows `isOpened=false`.
- **Where to look:** Search for `[devtools-plugin]` in `<pluginHome>/plugin-host.log`.
- **Checking the result in a script:** The `toggle-focused` RPC returns `{ ok, id, opened }`. Because DevTools opens asynchronously, `opened` can initially be `false`. Check the log entry written about 300 ms later.

## Releases

Update `version` in `plugin.json`, commit the change, and push a matching tag such as `v1.1.1`. GitHub Actions packages the plugin and creates the release.

## License

[AGPL-3.0 + No-Claude Addendum](LICENSE)

---

<p align="center"><strong>Community links</strong> · <a href="https://linux.do/">LINUX DO</a></p>
