BANG, BOOM, SPLAT! (Android fan port)
Version 1.5.6
======================================================================

An unofficial fan-made Android port of the Eddsworld game
"Bang, Boom, Splat!". It is not affiliated with or endorsed by
Eddsworld. All original game content belongs to its respective owners.

The game runs inside an Android WebView using the Ruffle Flash emulator
(WebAssembly), so no Flash Player is needed.


----------------------------------------------------------------------
1. DEVICE REQUIREMENTS
----------------------------------------------------------------------
These figures are estimates from testing, not formal benchmarks.

MINIMUM (single-player modes)
  - Android 7.0 (API 24) or newer
  - 2 GB RAM
  - A WebView with WebAssembly support (Android System WebView or
    Chrome, kept up to date)
  - About 100 MB of free storage
  - Expect low frame rates and long loading on phones at this level.
    Set Quality to Low and turn Music off (see section 3).

RECOMMENDED (smooth single-player)
  - Android 10 or newer
  - 4 GB RAM
  - A mid-range chipset or better
  - Latest Android System WebView / Chrome

RECOMMENDED FOR MULTIPLAYER VERSUS
  - Android 10 or newer
  - 4 GB RAM or more, mid-range chipset or better
  - Versus runs TWO game instances at once (one per player), on top of
    the main game, so it needs noticeably more power than normal play.
  - On low-end phones it can be very slow or fail to load. It was
    tested as working on a mid-range phone, but was too heavy for a
    low-end one.


----------------------------------------------------------------------
2. FEATURES
----------------------------------------------------------------------
  - The full game: Story Mode and the 10 arcade levels
  - Level Select with per-level scores and rankings
  - Multiplayer Versus: two players on one phone (details below)
  - Interface Settings: Quality, Language and Music
  - 4 interface languages: English, Spanish, Indonesian, Javanese
  - Adjustable on-screen reload button (side, height and size)
  - Stats, Codes and Delete Save Data in Options
  - Progress is saved automatically on the device

MULTIPLAYER VERSUS
  - Two players share one phone in landscape. The screen is split in
    half and each half is rotated so that the players face each other
    from opposite sides.
  - Player 1 plays as Edd (default skin). Player 2 plays as the
    Director (Bing Mode skin).
  - Flow: Options > Multiplayer Versus > Level Select > score attack >
    Results > Continue (back to Level Select) or Menu.
  - Highest score wins. On Level 4 (the boss level), whoever destroys
    the boss first wins.
  - Each player has their own score, time, ammo and reload button.
  - The "X" button in the centre exits the match.
  - Cheat codes are switched off during versus matches.
  - Locked (greyed out) until Story Mode is completed, or until the
    secret code "multitest" is entered (see section 4).

INTERFACE SETTINGS (Options > Interface Settings)
  - Quality: Low / Medium / High. Choose Low on weaker phones.
  - Language: English / Spanish / Indonesian / Javanese.
  - Music (Low End Recommended): On / Off.
      Off mutes all music (menu, levels and versus). Sound effects
      still play. Turning music off reduces load on weak phones.
      Default: On.


----------------------------------------------------------------------
3. TIPS FOR LOW-END PHONES
----------------------------------------------------------------------
  - Set Quality to Low.
  - Set Music to Off.
  - Close other apps before playing.
  - Keep Android System WebView / Chrome updated.
  - Avoid Multiplayer Versus if the game stutters in normal play.
  - In Versus, give the game a moment on the "Get ready" screen. It
    loads both players there, which can take a while on slower phones.


----------------------------------------------------------------------
4. CHEAT CODES
----------------------------------------------------------------------
Enter these in Options > Codes. Codes are not case-sensitive. Entering a
code unlocks it; most can then be switched on or off on the Codes screen.

  whysoserious     Switches the level-start countdown sounds from the
                   default "serious" sounds to the "3, 2, 1, GO"
                   voice countdown.

  chrisbingbong    Bing Mode: play with the Director skin.

  telford          Unlimited ammo.

  callumhowarth    Unlocks every level in Level Select.

  sukiliar         Auto-reload: reloads automatically when you run out
                   of ammo. Can be toggled on or off in the Codes
                   screen.

  multitest        Unlocks Multiplayer Versus immediately, without
                   finishing Story Mode. This code is specific to this
                   port. The unlock is permanent on that device.

Notes:
  - Entering a code that is already unlocked shows a "duplicate"
    response and changes nothing.
  - Delete Save Data in Options resets your progress.
  - Cheat codes do not apply inside Multiplayer Versus.


----------------------------------------------------------------------
5. KNOWN LIMITATIONS
----------------------------------------------------------------------
  - Multiplayer Versus is very demanding and may not run on low-end
    devices.
  - Performance depends heavily on the phone's WebView version.
  - This is a hobby fan project and may contain bugs.
