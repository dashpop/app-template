# Your app

This repository makes the iPhone and Android app of your game. It belongs to you, and everything runs in your own GitHub account.
Keep it private: your game's files are in here.

**With Studio:** open your game in Dashpop Studio, go to **Apps** and follow the steps. You only come here to add your keys, and to press
**Run workflow** when you send something to Apple (*Actions → App → Run workflow*, leave everything as it is).

## Your keys

*Settings → Secrets and variables → Actions → New repository secret.* GitHub shows them to nobody, not even to you.

| Name | What it is |
|---|---|
| `GOOGLE_PLAY_KEY` | the whole `.json` file of your Google service account |
| `UPLOAD_PASSWORD` | the password for your Android upload key. Studio makes one. Keep a copy somewhere safe |
| `APPLE_KEY` | the whole text of your `.p8` file from App Store Connect, a team key with the access "Admin" |

Dashpop can't read them. It can change the game's files here, but not the build files in `.github/workflows/`, and only those meet your keys.
Anybody you give write access to this repository could use your keys, so invite only people you trust.

## What is in here

| | |
|---|---|
| `dashpop.json` | the settings: names, version, prices, IDs |
| `store/` | the texts and pictures of your store page |
| `android/`, `ios/` | the two apps. Open them in Android Studio or Xcode if you like |
| `.github/workflows/app.yml` | builds the app and sends it to the stores |
| `.github/workflows/daily.yml` | looks at the stores every six hours: refunds and reviews |
| Release `game-…` | your game's files, `game.zip` |
| Release `upload-key` | made by your first Android build: the key that signs your app, locked with your password. **Never delete it** |

If you change a file yourself, Studio leaves it alone and tells you.

## Without Dashpop

Everything here keeps working without us. *Actions → App → Run workflow*, then choose:

- **android** or **ios**
- how far: **check** (are the keys right?), **try** (needs no keys; for Android you get a file for your phone), **test** (Google's internal test
  or TestFlight), **publish** (the public store), **refund** (gives one purchase at Google back)
- a version like `1.2`, and a build number higher than every one before

Before that, change `dashpop.json` and `store/texts.json` by hand. For Apple, `"third_party"` in `store/texts.json` must be `true`
when something in your game belongs to someone else and you may use it, otherwise `false`. For new game files, put your own `game.zip` into a new release and write its
tag and its SHA-256 checksum into `dashpop.json` under `zip`. Running something twice is safe: nothing is sent or sold twice.

To build on your own computer: unpack `game.zip` into `android/web` or `ios/web`. Then run `gradle :app:assembleTry` in `android/`, or open
`ios/Game.xcodeproj` in Xcode.

## When something goes wrong

Open the run under *Actions*. The step with the red cross says what is missing, and the summary has a link to the page where you repair it.
Nothing starts at all? Then this month's free builds are probably used up: *your GitHub settings → Billing*. An iPhone build costs about a
dollar of the free amount, an Android build a few cents.
