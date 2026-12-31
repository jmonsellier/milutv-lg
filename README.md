# MiluTV for LG TV

MiluTV is a player for your own IPTV lists (Xtream Codes, or an M3U URL) on LG TVs. It provides no channels, playlists or content.

This repository holds the official releases of the LG app, to install through the TV's Developer Mode while the app is in review for LG's store. No root needed. The source code is not published.

![Movies](screenshots/1-movies.jpg)

## What it does

- Live TV with a full guide, a live preview of the selected channel, and channel numbers typed on the remote
- Movies and series, with audio tracks, subtitles and resume
- SmartView: the versions of a movie (language, quality) grouped in one entry, with details from TMDB
- Kids Mode: the catalogue filtered by age, locked by a PIN code
- Works with the arrows of the remote and with the pointer and wheel of the Magic Remote
- 10 languages: English, French, Spanish, German, Italian, Portuguese, Dutch, Turkish, Russian, Arabic

| | |
|---|---|
| ![TV guide](screenshots/2-guide.jpg) | ![Versions of a movie](screenshots/3-versions.jpg) |

## Free and Premium

Free, without ads: live TV, movies, series, the guide, Kids Mode, 1 profile, playlists of any size, 3 SmartView details per 24 hours.

Premium adds unlimited SmartView details, up to 6 profiles and sync between your devices. It is not sold in the TV app: subscribe in MiluTV on your phone, then sign in with the same account on the TV.

## Also available on

iPhone, iPad, Apple TV, Android phones and tablets, Android TV, Fire TV, Windows and Mac. Download links: [milutv.app](https://www.milutv.app/#download).

For Samsung TVs (2018 and later), see [milutv-samsung](https://github.com/jmonsellier/milutv-samsung).

Sign in with the same MiluTV account on each device; with Premium, your progress, favourites and history follow you.

## Install

Needs webOS 4.0 or newer (2018 TVs and later). Tested on a 2018 LG OLED C8.

### 1. Turn on Developer Mode

Follow [webosbrew's guide](https://www.webosbrew.org/devmode/): create a free LG developer account, install LG's **Developer Mode** app on the TV, sign in, and turn on **Dev Mode Status**. After the restart, open the app again and turn on **Key Server**.

Use one LG account per TV (see the limits below).

### 2. Install MiluTV

**With webOS Dev Manager, from a computer**

1. Install [webOS Dev Manager](https://github.com/webosbrew/dev-manager-desktop/releases/latest) and add your TV.
2. Download the `.ipk` file from the [latest release](https://github.com/jmonsellier/milutv-lg/releases/latest).
3. In **Apps**, press **Install** and pick the file.

**With Homebrew Channel, on the TV**

If [Homebrew Channel](https://github.com/webosbrew/webos-homebrew-channel) is already on your TV, open its **Settings**, choose **Add repository** and enter:

```
https://raw.githubusercontent.com/jmonsellier/milutv-lg/main/repo.json
```

Go back to the list and press the refresh button, to the left of the gear icon: MiluTV then appears, and its updates too. Open it and press **Install**.

Tried on a 2018 LG OLED C8 without root, up to MiluTV's page in Homebrew Channel. The install itself from there has not been tried yet: if it fails, use webOS Dev Manager and [open an issue](https://github.com/jmonsellier/milutv-lg/issues).

## Developer Mode renews itself

LG's Developer Mode lasts 1000 hours (41 days). When it ends, the TV removes every app installed through it. LG's Developer Mode app has an **EXTEND** button that sets it back to 1000 hours; this version of MiluTV does the same by itself, at most once a day, about 30 seconds after you open it.

To do so, it reads the TV's Developer Mode session token and sends it to LG (`developer.lge.com`), over HTTPS. The token goes nowhere else: MiluTV never receives, stores or logs it.

It cannot do everything. Developer Mode still ends, and MiluTV is removed, if:

- you do not open MiluTV for 41 days in a row, with the TV online;
- the TV restarts ten times without a network connection;
- you sign in to the Developer Mode app of another TV with the same LG account.

Once the time has run out, it cannot be extended: turn Developer Mode on again and reinstall MiluTV.

The hours shown in LG's Developer Mode app may not move until the TV has been unplugged and plugged back in: the renewal happens on LG's side. If they still have not gone back up after that, press **EXTEND** there and [open an issue](https://github.com/jmonsellier/milutv-lg/issues): the renewal uses an address that LG does not document, and may change.

## When MiluTV reaches LG's store

Uninstall this version first, then install the one from the store, which does not need Developer Mode. Expect to sign in and add your list again on the TV.

## Problems

Please [open an issue](https://github.com/jmonsellier/milutv-lg/issues) with your TV's model and its webOS version. Never post your playlist's address or password.

## Links

[milutv.app](https://www.milutv.app/) · [Terms](https://www.milutv.app/terms/#lg) · [Privacy](https://www.milutv.app/privacy/) · support@milutv.app
