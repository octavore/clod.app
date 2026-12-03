# clod

<p align="center">
  <img src="docs/images/macos-clod-icon.png" width="96" height="96" alt="clod app icon" style="vertical-align: middle;" />
  &nbsp;&nbsp;
  <img src="docs/images/menu.png" width="240" alt="clod menu bar dropdown showing usage percentages" style="vertical-align: middle;" />
</p>

A macOS menu bar app for keeping an eye on your Claude usage.

Usage data refreshes automatically every 5 minutes, and also when the menu bar item is opened (if not refreshed in the the last 30 seconds).

If a fetch is rate limited, clod waits 60 seconds and retries automatically.

Uses Claude Code's private API token; if it expires, run Claude code (`claude`) to refresh it.

## Download

Download the latest build from the [releases page](https://github.com/octavore/clod.app/releases).

## Develop

Requires macOS 14+, Swift 6, and [crumble](https://github.com/octavore/crumble) for building/signing/packaging.

```sh
crumble run               # builds and runs the app
crumble build --install   # builds and installs to /Applications
crumble clean
swift format --in-place --recursive Sources/
```

## License

MIT