# Synxed Radio for Android

The Synxed in-game radio for native Android games: music stations,
playlists and DJ shows, the player (a small avatar, a capsule and the radio
ring), likes, and ads between songs. Kotlin, Android 7 (API 24) and newer.
It needs Android's own media library, Media3, and Kotlin's standard library; the
phone's own decoder plays the audio.

## Install

The library comes as ordinary Maven files in this repository's `maven/` folder.
Add the folder as a repository, for `com.synxed` only, in your game's
`settings.gradle.kts`. The version is in the address as well as in the
dependency: change both when you take a newer one.

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven {
            url = uri("https://raw.githubusercontent.com/synxed-dev/android-sdk/v0.8.2/maven")
            content { includeGroup("com.synxed") }
        }
    }
}
```

Then the library, in the game module's `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.synxed:radio:0.8.2")
}
```

The library is built against Android 17 (API 37), so the game must compile
against it too: compileSdk 37 or newer in the game's module (`compileSdk = 37`). Its minimum
Android version stays 7 (API 24). A game on an older `compileSdk` fails its
first build with an error about the library's metadata.

The SDK is built with Kotlin 2.4.10, and a game written in Kotlin needs Kotlin
2.3 or newer to read it. The Android Gradle Plugin's built-in Kotlin is 2.2
unless the game names a newer one, and 2.2 can't read the SDK, so name it:

```kotlin
// The game's top-level build.gradle.kts
plugins {
    id("org.jetbrains.kotlin.android") version "2.4.10" apply false
}
```

A game that shrinks its code needs no rules of its own: the library brings them.

## Use

```kotlin
SynxedRadio.start(activity, "your game key")

// Dialogue and the game's pause screen: the music carries on, quietly
SynxedRadio.lower();  SynxedRadio.restore()
// A cutscene, or anything else with sound of its own: the music stops and carries on after
SynxedRadio.pause();  SynxedRadio.resume()

// True while the player's radio ring or Hub code screen is open
SynxedRadio.isPlayerOpen

// The game's own mute, remembered between runs. It holds the song where it is.
SynxedRadio.isMuted = true

// Input the SDK can't see (touches, keys and controllers are seen already)
SynxedRadio.reportInput()

SynxedRadio.addListener(object : SynxedRadio.Listener {
    override fun onReady(test: Boolean) {} // test: the key is a test key
    override fun onSongChanged(title: String, artist: String) {}
    override fun onStateChanged(state: SynxedRadio.State) {}
    override fun onError(code: String) {} // for the game's logs: see "Keys and errors"
})
```

Your game's keys, a live one and a test one, are in Synxed for Developers. The
guides are at https://docs.synxed.com.

With only `start()`, the player appears over the game in the corner the
published look gives. To place it yourself, add a `SynxedPlayerView` over the
game (Views) or call `SynxedPlayer(placement)` (Compose, which the game brings
itself); the player sits in that corner, and `TOP_CENTRE` and `BOTTOM_CENTRE`
keep their edge on the left. Either way it keeps clear of the system bars and
cutouts. A game can place the player but not restyle it: the look you publish
in Synxed for Developers sets its ring, surface and tint colours and its avatar.

When the session says the game starts quiet, the player shows the first song
ready and waits: the player's play button, or `SynxedRadio.resume()`, starts it.
Skipping forward is the player's own button, within the session's limit; the
game has no call to skip, go back or pick a song.

A game that wants music to start on the person's first press in the game
calls `pause()` before the first song and `resume()` on that press: the first
song is made ready all the same, and `resume()` plays it at once. Until then a
game that isn't set to start quiet shows no player; the player appears with the
first song. Only a game set to start quiet shows the player waiting, with its
play button.

While the game has paused the radio, the play button shows the play icon, and
a press on it only clears the player's own pause, so the music starts as soon
as the game calls `resume()`.

### Muting, the background and the idle stop

The radio goes quiet when the game mutes it (`isMuted`), when the app goes to
the background, when the phone's volume is at zero, after a while with no
input, when the game or the player pauses it, when another app takes the
sound, and when headphones come out. After headphones come out it stays quiet
until the next input (a touch, a key, `reportInput()` or the player's play
button), so the music never moves to the phone's speaker by itself. When
another app takes the sound for good (its own music), the play button shows
the play icon, and one press takes the sound back and plays; coming back to the
game doesn't take it back on its own. When the radio starts, or plays again as
the game comes back from the background, it takes the sound, so music another
app was playing stops. Going quiet holds the song
where it is and it carries on from that point, so silence never moves the radio
on. Nothing downloads while it is quiet: within a second every download stops,
and a song interrupted mid-download carries on from where it stopped when the
music returns. The one exception is the first song, which is still fetched
before it has started (while a game set to start quiet waits for its play
button, while the game has called `pause()`, or with no input yet), so it
starts at once.

Touches, keys, and a controller's buttons, sticks, triggers and d-pad in the
activity showing the player count as input for the idle stop by themselves,
and still reach the game. Call `reportInput()` for any other input the game has.

### Back, keys and controllers

While the player's radio ring or "Link to Synxed Hub" code screen is open,
Android's Back (the button or the gesture), Escape on a keyboard and the B
button on a controller close it (the ring's open menu first; the code screen
goes back to the ring), and the game doesn't receive the press. With neither
open, the game gets it as before. The open ring also takes the arrow keys, Enter,
Space and Menu, and a controller's d-pad, left stick, A, X and Y. A game that
reads a controller or the keyboard itself, below the views, should treat every
press as the player's while `SynxedRadio.isPlayerOpen` is true.

A press is taken whole. The player acts on a press once, when it starts, and
never on its repeats. The press that closes the player stays the player's to
its end: its repeats and its release don't reach the game either. A press the
game was already holding when the player opened stays the game's: the player
leaves it alone, and the game gets its repeats and its release.

A game that reads input below the views gets the rest of the closing press all
the same, so once `isPlayerOpen` is false, wait for a new press: act on a
release only if you saw its press start.

```kotlin
var backHeld = false // a press of B this game saw start

fun onB(down: Boolean) {
    if (down) {
        if (SynxedRadio.isPlayerOpen) return // the player closes itself
        backHeld = true
        startBraking()
    } else {
        if (!backHeld) return // the rest of the press that closed the player
        backHeld = false
        stopBraking()
    }
}
```

### Permissions

The SDK itself asks for internet access only. Media3, the media library it
plays with, adds two more to a game's merged manifest: network state
(`ACCESS_NETWORK_STATE`) and wake lock (`WAKE_LOCK`).

With network state, the SDK hears the moment the network comes back, and
music is back within seconds. A game that removes it gets the SDK's growing
retry gaps instead, so music can take up to a couple of minutes to come back.
Network state also tells Wi-Fi from mobile data: on mobile data the SDK takes
the 32 kbps files. A game that doesn't want either permission removes it in
its own manifest:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" tools:node="remove" />
    <uses-permission android:name="android.permission.WAKE_LOCK" tools:node="remove" />
</manifest>
```

Without network state the SDK can't tell Wi-Fi from mobile data, so it always
takes the smaller audio file. Without wake lock nothing changes: the radio
only plays while the game is on screen.

### Ads from partners

The Android player's **tracking version is 0.4.0**: from this version on, the
radio may answer an ad slot with a partner's ad (turms) whose tracking
addresses the player calls from the device as the ad is heard (impression and
start, the quartiles, complete, click, and error). Each address is called once,
with a plain request that carries the system's own user agent and nothing of
Synxed's.

**The advertising ID.** The SDK never adds the advertising ID permission
(`com.google.android.gms.permission.AD_ID`) or Google's advertising ID library.
It reads the ID only in a game that has both of its own, and only when the
player hasn't limited it. Such a game answers "yes" to the advertising ID
question in the Play Console's app content declaration, and lists the
advertising ID under "Device or other IDs" in Data safety.

**What passes to whom.** With each ad request the radio sends Synxed's ad
service the device's user agent and language, the consent values below, and
the advertising ID where it may. Synxed passes them on to turms, which
receives the advertising ID only where the player's consent allows it. None of
these values is stored on the device, logged, or put in an event, and a
kids-mode game sends none of them.

**Consent.** A consent tool that stores the IAB values (TCF 2.2, GPP, US
privacy) in the app's default SharedPreferences is read by itself, each time
an ad is asked for. A game with no such tool gives the player's choices:

```kotlin
SynxedRadio.setPrivacy(PrivacySignals(gdprApplies = true, tcString = consentString))
SynxedRadio.setPrivacy(null) // back to the consent tool's stored values
```

Your values win over the stored ones, but never hide a stored refusal they say
nothing of. A stored US privacy string counts where you give none, and stored
GPP values where you give neither a GPP string nor section IDs. Section IDs
without a string never lift what the stored ones hold back. `gdprApplies = false`
without a TC string of yours doesn't lift a stored "GDPR applies": the stored
string then decides.

The radio leaves the advertising ID out of its ad requests, and the other values
still go, when:

- GDPR applies, and the TC string is missing, can't be read, or doesn't give
  consent for all of Purposes 1 (storing and reading information on the device),
  3 (a personalised ads profile) and 4 (choosing personalised ads). GDPR counts
  as applying unless the values say it doesn't, and always where the radio says
  it does: in the EEA, the UK, Switzerland and the EU's outermost regions, or
  when it can't tell the player's country;
- the US privacy string opts the player out of sale, or can't be read;
- the GPP section IDs name a US section (6 and up) or can't be read, with or
  without a GPP string, or a GPP string comes without them. The SDK doesn't read
  what a GPP section says, so it holds the ID back rather than guess.

The ad request
says `limit_ad_tracking: true` whenever no ID goes, for any reason (also when
your game lacks the library or the permission, or the device limits ad
tracking), and `limit_ad_tracking: false` when the ID goes.

**app-ads.txt.** A game that plays partners' ads lists them in the
`app-ads.txt` on the website its store listing names. turms's lines are in the
guides.

### Saving liked songs

A player can keep the songs they like in their own music service. The first
like with nothing linked opens a screen with the services the radio offers:
Apple Music, whose "Link account" saves each like to the player's library, and
Spotify, whose "Listen on Spotify" opens the song playing so they can like it
there. After each like, the small player says for 3 seconds what
happened ("Liked on Apple Music", "Not on Apple Music yet", and so on). Likes
that couldn't be saved yet wait on the device; the ring's menu counts them beside
"Link account", whose screen offers "Save all", and the SDK tries them again by itself when the game comes
back to the front or the network returns, at most once a minute. Kids-mode
games show none of this.

"Link account" opens the radio's connect page as a Custom Tab where the
phone's browser offers one, in the browser otherwise. To bring the player back
to the game when they're done, **declare a browsable intent filter with your
game's own scheme on the activity that shows the game, and register that scheme
in Synxed for Developers**:

```xml
<activity android:name=".GameActivity" android:exported="true" android:launchMode="singleTask">
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="yourgame" android:host="synxed" android:path="/streaming" />
    </intent-filter>
</activity>
```

The SDK reads the first such scheme from your manifest and asks the connect
page to come back to `yourgame://synxed/streaming`. `singleTask` brings the
running game to the front and closes the tab over it. A scheme that isn't
registered, or a game that declares none, still works: the player comes back
to the game themselves. Either way the SDK asks the radio which services are
linked once the game is back in front. Neither the SDK nor the game ever
learns the player's account in the service: the radio holds the link.

### Link to Synxed Hub

From the ring's menu a player can link the game to their own Synxed Hub
account, by a link to the Hub app or a code that works once, for 10 minutes. The SDK is
told only whether this install is linked. If it is, the same menu row opens a
screen that says so, with no code. The SDK never learns which account, and
tells your game neither. A kids-mode game never offers the link. (Where the
radio offers no music service, the row is called "Link account".)

### Data safety

For the Data safety form in the Play Console, the SDK collects:

- **Device or other IDs:** a random install ID made on the device. It isn't
  the advertising ID. The advertising ID is read only in a game that includes
  Google's advertising ID library and the `AD_ID` permission itself, and goes
  only with an ad request (see "Ads from partners").
- **App activity (app interactions):** listening events: a session started
  (`session_started`), songs started, finished, stopped, skipped, liked and
  shared (`song_started`, `song_completed`, `song_stopped`, `skip`, `like`,
  `share`), how long a song has been heard so far (`song_progress`), station
  changes (`station_changed`), mutes (`mute`, `unmute`) and a sponsor's
  station ident heard (`ident_played`).
- **App activity (other):** ad events: an ad slot reached, and its ad
  started, completed, failed or clicked (`ad_slot_reached`, `ad_started`,
  `ad_completed`, `ad_failed`, `ad_clicked`); and an ad's report, which a
  player sends from "About this ad": a reason from a fixed list, with what
  the ad's entry gave (its slot, source, IDs, advertiser and station) and no
  words of the player's own.
- **App info and performance (diagnostics):** error reports: an error code,
  such as a file that couldn't be downloaded or read (`error`), and which of
  a file's addresses failed (`cdn_failover`).
- **Location (approximate location):** the country each request comes from,
  which Synxed's server works out from the network address and keeps with
  the radio's events. The SDK reads no location from the device. Google asks
  for this all the same: "Approximate location that is inferred, such as via IP
  address or Access Point Name, must be disclosed here".
- **Personal info (user IDs):** only after a step the player takes, on a
  Synxed web page, never in the SDK. Either step makes Synxed's side tie this
  install to an account of the player's:
  - the Synxed Hub account they link the game to (see "Link to Synxed Hub");
  - their connection to a music service, which Synxed keeps on its side,
    sealed, to save their liked songs (see "Saving liked songs").

  The SDK itself sends no account ID.

All of it is sent encrypted.

**Purposes, type by type**, as the form asks:

| Type | Purposes |
| --- | --- |
| Device or other IDs: the install ID | App functionality, Analytics, Advertising or marketing |
| Device or other IDs: the advertising ID, where read | Advertising or marketing |
| App activity (app interactions) | App functionality, Analytics |
| App activity (other): ad events | Analytics, Advertising or marketing |
| App info and performance | Analytics |
| Approximate location | Analytics, Advertising or marketing |
| Personal info (user IDs) | App functionality |

The ad events measure the partner's ad among others: Google's "Advertising or
marketing" covers "measuring ad performance".

**Shared, for advertising or marketing:** for each partner ad, Synxed's server
asks the ad partner. It passes:
- the device's network address, user agent and language;
- the country;
- an ID made from the install ID, and one made from the session's;
- the advertising ID, where the player's consent allows it;
- the consent strings.

The device then fetches the ad and reports it heard to the partner. In the form,
mark these as **shared** for "Advertising or marketing":
- Device or other IDs;
- Approximate location;
- App activity (other).

Where the player's consent allows personalised ads, the ask is marked for
targeting. What the partner then does with it is the partner's. Answer from
your ad partner's own word whether it builds ad profiles from what it gets.
Google doesn't count such use as service-provider work.

**Deleting data:**
- **A linked player** can delete their Synxed Hub account, which removes the link, the Hub's listening history and their
  points. The radio's own play records stay, under the install ID, no longer tied to the account.
- **A connected music service:** the player can disconnect it, which removes the kept connection.
- **An install with no Hub link:** Synxed has no way to delete its data by install ID.

Answer the form's deletion question accordingly.

The install ID and its listening data **may be linked to a user**: a player
can link the game to their own Synxed account through "Link to Synxed Hub",
opened from the radio ring's menu. That link is optional and the player's choice; once it is
made, Synxed's side ties this install's ID and its listening events to that
account. A kids-mode game never offers the link.

A liked song is also sent, with the install's session, to save it in the music
service the player linked (see "Saving liked songs"). The likes not yet saved
wait on the device: each song's track ID and what it played on, at most 200.
Nothing about the player's account in the service reaches the device or the
game.

Session starts and queue requests also carry what the radio needs to go on from
where it was: the station, playlist or show, the place in it, the Shuffle
choice, the songs played in the last hour, today's ad count, the songs since the last ad, and the
device's offset from UTC in minutes, so a daily limit follows the player's own
local day.

**What it keeps on the device,** in the app's `noBackupFilesDir/synxed/`, which
Android's backup never copies:
- `state.json`: the install ID; mute and Shuffle; the station, playlist or
  show last played, and where each playlist or show had got to; the likes and
  the likes waiting to be saved (at most 200 each), and whether the music
  services were offered and the player chose to listen on one; the songs
  played lately, so they aren't repeated; today's ads, skips and when a
  sponsor's message last played, and the last ad slot, for their limits; the
  end of a song or an ad cut off part-way, so it's still sent; and the events not yet
  sent (at most 500; the oldest go first);
- `audio/`: the cached songs and covers, encrypted, at most 200 MB (the ones used
  longest ago go first);
- `cache-key.bin`: the cache's key, wrapped by the Android Keystore.

Clearing the app's storage or uninstalling the game removes all of it. The SDK
then makes a new install ID. Nothing else is kept, and the SDK writes nothing
to the log.

**Erasing it.** A game can erase all of it for its player, from a settings
screen say:

```kotlin
SynxedRadio.eraseLocalData(context) { /* done, on the main thread */ }
```

- **It erases** `state.json`, every file in `audio/` (the songs and their
  covers), `cache-key.bin`, the cache's Android Keystore keys, any file left
  part-written under `synxed/`, the covers the player holds in memory, and the
  mute choice.
- **The radio stops first,** as `stop()` stops it, but sends nothing more: not
  even the events `stop()` would have sent. A request already on its way may
  still arrive; the SDK doesn't wait for it.
- **The files go off the main thread.** The callback (optional; Java can leave
  it out) runs on the main thread once the erase has finished. It also runs
  if the erase couldn't run or finish (the phone refused it a thread, say),
  and then not everything may be erased. Nothing throws to the game.
- **The next `start()`** is a first run, with a new install ID. A `start()`
  called before the callback waits for the erase, so it never reads the old
  files. A radio never started, or stopped just before, is erased the same way.

It doesn't touch what Synxed already received under the old install ID. It stays.
Unless the player linked the game to Synxed Hub, Synxed can't find it from
anything they could tell us: see https://synxed.com/legal/privacy.

### Which radio it talks to

The SDK talks to the Synxed radio, `https://radio.synxed.com`, in debug and
release builds alike. A game sets nothing for this.

### The player on the screen

Android can't blur the game behind the player's own view, so the panels of
words ("Where do you listen?", "Link to Synxed Hub", "About this ad") and the
radio ring's dark layer are drawn almost solid, and the game doesn't show
through the words.

A screen reader hears the mini player as one element: "Synxed radio", the song
and artist, "Tap to open, double-tap to like." During an ad it hears the
advertiser and "Tap to open." only, since an ad can't be liked. Open, the
player reads what is playing first (the song, artist, brand label, sponsor and
time, or "Ads" and the advertiser during an ad), then each control, and a new
song is read out once, whether the player was open or opens with it. While a
screen reader runs, the open player doesn't shrink back to the mini player on
its timer. Each control is reported where a finger presses it, its 44-point
touch area, not only its drawn icon. On the "Link to Synxed Hub" code screen a
screen reader reads the instructions, the code, the QR code (as the link it
holds), the address under it and "Already linked? You can unlink in the Hub."

Share in the ring's menu is drawn dimmed and does nothing for a song with no
share link, and isn't there during an ad or in a kids-mode game.

The mini player follows the phone's text size (Settings, Display, Font size). It
grows with it until the full player no longer fits the screen's width; then it
stays at the largest size that fits. The radio ring is always as large as the
screen allows, and its words are never under 11 points.

### Keys and errors

`start()` with no key, or one shorter than 16 characters, gives `onError` the
code `invalid_key` at once, and nothing is sent. A key the server refuses also
gives `invalid_key`, and the radio stays off and hidden.

`player_too_old` means the server no longer takes this version of the library:
the radio stays off until the game ships a newer one. Any other request the
server refuses for good (its status 400, 401 or 403) also leaves the radio off
until the next start.

The radio handles every other fault itself, and `onError` is only for your
logs: `network` (no answer from the server), `bad_response` (an answer it
couldn't read), `audio_unavailable` (a song that couldn't be fetched or played),
`internal` (a fault inside the library), the server's own code, or `http_` and
the status when the server gave none.

"Shop now" on an ad counts one click per ad, however often it is pressed.

### Song names in other scripts

The player's own words are English. A song's title and artist, and the station, sponsor and advertiser names, are
shown as the radio sends them, with nothing for a game to set. Onest, the player's font, covers Latin and Cyrillic;
for every other script the phone draws the letters from its own fonts, right to left where the script is. A name with a
kana letter is drawn in the Japanese forms whatever the phone's language; a name of Chinese characters alone is drawn in
the forms of the phone's language. Nothing is bundled for these scripts.

## What the radio costs your game

- **The library** is a file of about 0.95 MB, before your game's own code shrinking, and Media3 beside it.
- **Playing** takes about 30 ms a second of one core in the game's process and about 17 MB of memory. The small player
  draws nothing per frame.
- **Network:** about 0.7 MB per minute of music. In the background the radio stops, with no network.

Measured with version 0.4.9 on an Android 17 emulator. A phone's numbers will differ, and the open radio ring, which
came later, isn't in them.

## Tested on

Android 16 and 17 (API 36 and 37), on the emulator.

## Licence and help

The SDK is under the Synxed SDK Licence (`LICENSE`), and what it bundles under
its own licences (`THIRD-PARTY-NOTICES`). Both also ship inside the library, in
its assets under `synxed/`. It isn't open source. Your game's repository needs
only the lines above, never a copy of the library.

What changed in each version is in `CHANGELOG.md`. For anything else, write to
support@synxed.com.
