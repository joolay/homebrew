# TV Updater 2.3 (LG webOS, rooted + Homebrew Channel)

Keeps the apps on your TV up to date without opening Homebrew Channel. 2.0 has **no service of its own** (1.x needed `io.joolay.tvupdater.service`, which never registered on some TVs). It is a plain web app that uses Homebrew Channel's own service (`org.webosbrew.hbchannel.service`: `install` and `exec`), so nothing extra has to be installed or started.

- It reads more than one repo (`REPOS` in `hb-updater.js`: JoolzTV, then webOS Homebrew; change with `setConfig({repos:[{id,name,url,all}]})`) and the screen groups apps by repo. Other repos only list apps already installed. A repo that can't be read shows one error line and the others carry on. The webOS Homebrew address is not verified yet.
- **Update one app:** Down to an app row, OK. **History** lists every update, install and roll-back (kept in the app and in `/var/lib/webosbrew/joolay-updater-history.json`).
- **Roll back:** at most 3 saved versions back from the one installed. Right on an app (or OK on a History entry) lists its saved versions from `webosbrew/archive.json` (the release workflow adds every released IPK; only the JoolzTV repo has one). Pick one, OK twice. The app is then held: no automatic update until a release newer than the one you undid. Not verified on a TV: whether webOS accepts an older version over a newer one.
- **Browse:** repos > apps of a repo (All / Installed / Updates, 8 per page) > one app (details, Install or Update, older versions). Installing an app that is not on the TV is only ever done from here, after you confirm.
- `hb-updater.js` reads each feed (the JoolzTV one is `webosbrew/apps.json`), compares each listed app's manifest version with what the TV reports, and asks Homebrew Channel to install newer IPKs (sha256 checked). Automatic updates only touch apps already on the TV. It updates itself last (a timer reopens it).
- Opening the app checks for updates by itself (it only lists them; *Update all* installs).
- The screen has *Check now*, *Update all* and *Auto-update* (writes/removes `/var/lib/webosbrew/init.d/90-joolay-updater`, which opens this app with `auto:true` 2 min after boot and then every day at a time you pick, 03:00 unless changed; the *Time* button moves it on one hour per press). It only opens the app when the TV is idle (home screen or nothing running); if something else is on screen it tries again every 10 minutes for up to 3 hours, so it never covers a running app).
- The JoolzTV launcher (`app-flix`, 2.1.2+) carries the same `hb-updater.js` and updates itself through it.
- Remote: Left/Right move between buttons, OK presses, Back exits.

## Release
Run Actions > Release (or tag `updater-v2.1.0`) to build the IPK and manifest. Install once from Homebrew Channel (it replaces 1.x).

## Not verified on a real TV
The logic is tested against a fake Homebrew Channel (`node app-updater/test/test.js`, `node app-flix/test-launcher.js`). The real Homebrew Channel calls follow its documented `install` and `exec` methods but have not run on the TV yet.
