# VicMobile Apps

Apps for [VicMobile](https://github.com/schellervictorkastrup), installed from its **Store**.

| | App | Version | Kind | Size | About |
|---|---|---|---|---|---|
| <img src="apps/dk.vicmobile.gputest/icon.png" width="40" height="40"> | **GPU Test** | 1.0 | VicMobile app | 180 KB | Draws moving colour bands with the phone's GPU through SYS_GPU, and shows how long each GPU frame takes. |
| <img src="apps/dk.vicmobile.hello/icon.png" width="40" height="40"> | **Hello** | 1.0 | VicMobile app | 146 KB | Written in plain ARM64 assembly against the VicMobile ABI - the same path a V+ compiler takes. |
| <img src="apps/dk.vicmobile.layouttest/icon.png" width="40" height="40"> | **Layout Test** | 1.0 | Android, converted | 92 KB | An ordinary Android app built to test VicDroid's layout XML: wrapping text, buttons, a card, a nine-patch panel, a check box, a progress... |
| <img src="apps/dk.vicmobile.paint/icon.png" width="40" height="40"> | **Paint** | 1.0 | VicMobile app | 181 KB | Finger painting with eight colours and three brush sizes. Uses your accent colour. |
| <img src="apps/dk.vicmobile.snake/icon.png" width="40" height="40"> | **Snake** | 1.0 | VicMobile app | 181 KB | The classic. Swipe to steer, eat apples, and don't bite your own tail. |

## How the Store uses this repo

The Store reads `index.json` from
`https://raw.githubusercontent.com/schellervictorkastrup/VicMobile-Apps/main/index.json`
and downloads the `.vpk` packages it lists, checking each one's SHA-256.
In QEMU that happens online (*Store, Check for updates*). The Galaxy S6 edge
has no Wi-Fi driver yet, so there the apps come from the last sync, built
into the boot image: `make s6-store STORE_REPO=schellervictorkastrup/VicMobile-Apps`.

Keep this repo **public**: the phone can't sign in to GitHub.

## Adding an app

From the VicMobile source folder:

```sh
python3 tools/store_repo.py add path/to/this/repo MyApp.apk --category Games
cd path/to/this/repo && git add -A && git commit -m "Add MyApp" && git push
```

`add` takes Android `.apk` files (and `.apkm`/`.xapk` bundles), `.deb` packages
and VicMobile `.vpk` packages. APKs are converted to `.vpk` first. Adding an
app again with a newer version replaces the old one. `remove` takes package
names, such as `dk.vicmobile.paint`.

Don't edit `index.json` or this README by hand: `store_repo.py` rewrites them.

_Catalog updated 2026-12-22T16:20:39Z, 5 apps._
