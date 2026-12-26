<h1 align="center">DevTools on F12</h1>

<p align="center"><strong>简体中文</strong> · <a href="README.en.md">English</a></p>

<p align="center">
  <img src="icon.svg" width="180" height="180" alt="DevTools on F12">
</p>

<p align="center"><strong>按下 F12，为当前 Claude 页面打开独立的开发者工具窗口。</strong></p>

<p align="center">
  <a href="#安装">安装</a> ·
  <a href="#快捷键">快捷键</a> ·
  <a href="#常见问题">常见问题</a> ·
  <a href="#发布">发布</a> ·
  <a href="#许可证">许可证</a>
</p>

这是 [LiteLoaderCC](https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/README.md) 官方插件，由 LiteLoaderCC 组织维护，与 Anthropic 无关。

## 安装

1. 确认 Claude Desktop 已安装并启用 LiteLoaderCC。
2. 从 [GitHub Releases](https://github.com/LiteLoaderCC/LiteloaderCC-Devtools/releases) 下载插件 ZIP 并解压。
3. 把整个 `devtools-plugin` 文件夹放进对应系统的插件目录，然后重启 Claude。

| 平台 | 默认插件目录 |
| --- | --- |
| Windows | `%APPDATA%\LiteLoaderCC\plugins\` |
| macOS | `~/Library/Application Support/LiteLoaderCC/plugins/` |

后续可在 **Claude 设置 → LiteLoaderCC** 主页更新插件。

## 快捷键

| 平台 | 主快捷键 | 备用快捷键 |
| --- | --- | --- |
| Windows | <kbd>F12</kbd> | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>I</kbd> |
| macOS | <kbd>F12</kbd> | <kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>I</kbd> |

先点一下要查看的 Claude 页面，再按任一快捷键。要关闭 DevTools，回到原页面再按一次，或直接关闭 DevTools 窗口。焦点在 DevTools 窗口内时，快捷键不会触发。

在 **Claude 设置 → LiteLoaderCC → DevTools on F12** 中可以分别开关两个快捷键，修改后立即生效。

## 常见问题

插件在主进程通过 `before-input-event` 监听快捷键。快捷键只作用于当前接收键盘输入的 `webContents`，不依赖页面的 `contextIsolation` 或 `sandbox` 设置。

- **打不开 DevTools？** 以 `devTools: false` 创建的窗口或视图无法打开 DevTools，日志会显示 `isOpened=false`。
- **去哪看日志？** 在 `<pluginHome>/plugin-host.log` 中搜索 `[devtools-plugin]`。
- **脚本返回值怎么看？** RPC `toggle-focused` 返回 `{ ok, id, opened }`。DevTools 异步打开，`opened` 可能暂时为 `false`，以约 300 毫秒后的日志为准。

## 发布

更新 `plugin.json` 的 `version`，提交后推送对应的版本标签（如 `v1.1.1`）。GitHub Actions 会自动打包并创建 Release。

## 许可证

[AGPL-3.0 + No-Claude Addendum](LICENSE)

---

<p align="center"><strong>友情链接</strong> · <a href="https://linux.do/">LINUX DO</a></p>
