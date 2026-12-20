# TomeShelf

![TomeShelf for Linux: the desktop app (left) and the terminal app (right), both on Books Home](screenshots/linux/apps.webp)

TomeShelf is an independent, third-party client for [Audiobookshelf](https://www.audiobookshelf.org/) (ABS), the self-hosted server for audiobooks and podcasts. It is not affiliated with the Audiobookshelf project. It runs on Linux, iOS, iPadOS and macOS.

- **Linux**: free. A desktop app and a terminal app.
- **Apple**: [TomeShelf on the App Store](https://apps.apple.com/us/app/tomeshelf/id6761666925). One purchase covers iPhone, iPad and Mac.

TomeShelf is in active development. Work on it started in March 2026. The Linux apps had [more than 40 releases](https://github.com/Tuareg0xFFFF/TomeShelf-PUB-/releases) after the first one in September 2026. Each new Linux release is signed, and the updater checks the signature before it installs the release. Automatic tests cover the shared core and each app.

The design and the features of TomeShelf come from how I listen to audiobooks and podcasts:

- A native app on each platform, from one code base.
- A modern design.
- Automatic sync with the ABS server.
- A full offline mode. Turn on the Offline Library for a server, and the app keeps a copy of each book on the device. With or without the Offline Library, you can download one book or remove its download. Podcast episodes work in the same way: you decide which episodes to keep.
- Podcasts are a full part of the app. Discover finds new shows and adds them to your ABS server, which downloads their episodes.
- Book collections that you can make and change in the app.
- Playback control at night with no screen, keyboard or mouse: one, two or three presses of AirPods control playback.
- A sleep timer that sets itself: again at the next play, or when playback starts at night.
- One search for books and podcasts.

> For help, see [Support](SUPPORT.md). For a question or an idea, start a [discussion](https://github.com/Tuareg0xFFFF/TomeShelf-PUB-/discussions).
>
> ❤️ TomeShelf for Linux is free. If it is useful to you, you can support its work with a tip on [PayPal](https://paypal.me/tuaregoxffff) or [Ko-fi](https://ko-fi.com/tuaregoxffff).

---

## Linux

TomeShelf for Linux is free, and it has two apps. Use the one that you like:

- **TomeShelf Desktop** (`tomeshelf-gui`): an ultra-fast, GPU-accelerated desktop app.
- **TomeShelf** (`tomeshelf-tui`): the same app in your terminal, with real cover images.

Both apps take the keyboard and the mouse.

One install gives you both apps and the daemon (`tomeshelf-cli`), which plays the audio, downloads books and episodes, and keeps the library.

The apps have the same sync, Offline Library and progress as the Apple app.

A 54-second demo, with no sound: the desktop app first, then the terminal app.

https://github.com/user-attachments/assets/ce088bfc-9e76-4ceb-bba6-3ad2a4712d27

### Desktop app

<table>
<tr><td align="center" width="50%"><img src="screenshots/linux/desktop/books-home.png" width="440" alt="Home"><br><b>Home</b></td><td align="center" width="50%"><img src="screenshots/linux/desktop/books-library.png" width="440" alt="Books"><br><b>Books</b></td></tr>
<tr><td align="center" width="50%"><img src="screenshots/linux/desktop/book-detail.png" width="440" alt="Book details"><br><b>Book details</b></td><td align="center" width="50%"><img src="screenshots/linux/desktop/stats.png" width="440" alt="Stats"><br><b>Stats</b></td></tr>
<tr><td align="center" width="50%"><img src="screenshots/linux/desktop/podcasts-home.png" width="440" alt="Podcasts home"><br><b>Podcasts home</b></td><td align="center" width="50%"><img src="screenshots/linux/desktop/podcast-episodes.png" width="440" alt="Podcast episodes"><br><b>Podcast episodes</b></td></tr>
<tr><td align="center" width="50%"><img src="screenshots/linux/desktop/discover.png" width="440" alt="Discover"><br><b>Discover</b></td><td align="center" width="50%"><img src="screenshots/linux/desktop/settings-appearance.png" width="440" alt="Themes"><br><b>Themes</b></td></tr>
<tr><td align="center" width="50%"><img src="screenshots/linux/desktop/player.png" width="440" alt="Player"><br><b>Player</b></td><td align="center" width="50%"><img src="screenshots/linux/desktop/books-home-light.png" width="440" alt="Light theme"><br><b>Light theme</b></td></tr>
</table>

The desktop app shows the library as grids and rows of covers:

- **Sidebar**: the sections of each library. Books have Home, Books, Series, Collections, Authors, Narrators and Stats. Podcasts have Home, Podcasts, Discover and Queue. The server menu at the top changes to another server.
- **Detail pane**: the cover, the progress, the download state and the description of the selected item. A click selects an item, and a second click opens or plays it.
- **Player**: a bar under each screen, and a full player with the chapters, the speed and the sleep timer. The sleep timer can set itself again at the next play, or when playback starts at night.
- **Discover**: the Apple Podcasts charts of your region, the genres and a search. Open a show to see its episodes before you subscribe. After a subscribe, the app can fetch the older episodes of the show.
- **Menus**: right-click a cover for Mark as Played, Download, Favorites, Add to Collection and the other commands.
- **Back and Forward**: the buttons in the header, or Alt+Left and Alt+Right. The back and forward buttons of a mouse also work, and so does a sideways swipe with two fingers on a touchpad.
- **Keys**: the same keys as the terminal app. Settings → Keys lists them.
- **Themes**: 40 built-in themes, for example TomeShelf, Tokyo Night, Catppuccin, Gruvbox, Nord and Rosé Pine. Choose a light one and a dark one, or follow the system. You can also choose an accent color, the font and the text size. Put your own theme files (JSON) in `~/.config/tomeshelf/themes/`.
- **Omarchy**: on [Omarchy](https://omarchy.org), choose Follow Omarchy. TomeShelf then changes its theme with your desktop.

### Terminal app

[![Built With Ratatui](https://ratatui.rs/built-with-ratatui/badge.svg)](https://ratatui.rs/)

<table>
<tr><td align="center" width="50%"><img src="screenshots/linux/books-home.png" width="440" alt="Home"><br><b>Home</b></td><td align="center" width="50%"><img src="screenshots/linux/books-collections.png" width="440" alt="Collections"><br><b>Collections</b></td></tr>
<tr><td align="center" width="50%"><img src="screenshots/linux/books-player.png" width="440" alt="Player"><br><b>Player</b></td><td align="center" width="50%"><img src="screenshots/linux/books-miniplayer.png" width="440" alt="Mini player"><br><b>Mini player</b></td></tr>
<tr><td align="center" width="50%"><img src="screenshots/linux/books-stats.png" width="440" alt="Stats"><br><b>Stats</b></td><td align="center" width="50%"><img src="screenshots/linux/podcasts-home.png" width="440" alt="Podcasts home"><br><b>Podcasts home</b></td></tr>
<tr><td align="center" width="50%"><img src="screenshots/linux/podcasts-discover.png" width="440" alt="Discover"><br><b>Discover</b></td><td align="center" width="50%"><img src="screenshots/linux/podcasts-player.png" width="440" alt="Episode player"><br><b>Episode player</b></td></tr>
</table>

The terminal app has the same sections, detail pane, player and menus as the desktop app. Use the keyboard or the mouse: click, right-click for a menu, scroll, and drag the border of a pane. Press `?` for the keys of each screen.

The terminal app draws real cover art in terminals with an image protocol: kitty, Ghostty and WezTerm (kitty graphics), and foot, WezTerm and xterm (sixel). In other terminals, a cover is a tile with the initials of the title. tmux does not pass images, so its panes show tiles. `tomeshelf-tui --covers` tells which protocol the terminal has, and why.

### How it works

TomeShelf for Linux is three programs. The daemon does the work, and the two apps show it.

- **Daemon** (`tomeshelf-cli`): the Swift core of TomeShelf, the same code as the Apple app. It has no window. It syncs with ABS, plays the audio, downloads books and keeps the library for both apps.
- **Swift on Linux**: the daemon contains the Swift standard library, so you do not install Swift. It needs glibc 2.39 or later and the libraries in [Requirements](#requirements).
- **Library**: the data for offline use is cached in a SQLite database in `~/.local/share/TomeShelf`.
- **Audio**: libmpv, the player library of mpv, through PipeWire or PulseAudio. It plays a downloaded book from the disk, and it streams other books from ABS.
- **Downloads**: libcurl. For the same file, it uses about one twelfth of the CPU time of the Swift network library on Linux.
- **Sign-in**: the daemon keeps the tokens in the keyring of your desktop (GNOME Keyring or KWallet) through libsecret. If no keyring runs, it keeps them in a file that only your user can read.
- **Control API**: the apps talk to the daemon over HTTP on 127.0.0.1 only, with a token from a file that only your user can read. The daemon sends each change to the apps at once (server-sent events).
- **Media keys**: the daemon shows the item that plays to the desktop over D-Bus (MPRIS). Media keys, headset buttons and the media controls of the desktop work.
- **Desktop app** (`tomeshelf-gui`): Rust and GPUI, the UI framework of the Zed editor. GPUI draws the full window on the GPU, so large grids of covers scroll smoothly.
- **Vulkan**: GPUI draws through wgpu, which uses Vulkan, or OpenGL ES if Vulkan is not available. The app connects directly to Wayland or X11, with no GTK or Qt.
- **Terminal app** (`tomeshelf-tui`): Rust and ratatui. It needs no graphics driver, and it works in any terminal.
- **Terminal graphics**: covers are real pictures in terminals with an image protocol: kitty graphics (kitty, Ghostty, WezTerm), Sixel (foot, xterm) or iTerm2. The app asks the terminal at start. With no protocol, each cover is a tile with the initials of the title.
- **One daemon**: if a daemon runs, an app attaches to it. If no daemon runs, the app starts one, and stops it when the app closes.

### Requirements

- x86_64 or aarch64, with glibc 2.39 or later: Ubuntu 24.04 or later, Debian 13 or later, Fedora 40 or later, and rolling distros.
- The daemon: mpv (libmpv), libsecret, SQLite, libcurl and D-Bus.
- The desktop app: Vulkan or OpenGL ES with a driver for your GPU, on Wayland or X11. A desktop install has most of these already. `tomeshelf-gui --check` lists the parts that your system does not have, and the command that installs them.
- The installer: curl, tar and sha256sum. With `openssl`, it also checks the signature of the release.

### Install

You do not need root:

```bash
curl -fsSL https://raw.githubusercontent.com/Tuareg0xFFFF/TomeShelf-PUB-/main/install.sh | bash
```

The installer puts TomeShelf in `~/.local/opt/tomeshelf` and links `tomeshelf-gui`, `tomeshelf-tui` and `tomeshelf-cli` into `~/.local/bin`. If that directory is not on your `$PATH`, the installer tells you the line to add. It also adds TomeShelf Desktop and TomeShelf to the app menu of your desktop.

The installer checks the system libraries of the daemon and of the desktop app. If your system does not have a library, the installer prints the command that installs it on your distro.

### Start

**Desktop app**: open TomeShelf Desktop from the app menu, or run:

```bash
tomeshelf-gui
```

With no server, the app opens on Servers. Click Add Server and sign in.

**Terminal app**: open TomeShelf from the app menu (it runs in a terminal), or run:

```bash
tomeshelf-tui
```

On the first start, the terminal app opens the form to add your server. One copy of the terminal app runs at a time.

### Stop

**Desktop app**: close the window. If the app started the daemon, the daemon stops too, and playback stops.

**Terminal app**: press `q`. If the app started the daemon and something plays, the app asks first: *Playback will stop — quit? (y/n)*. When you close the terminal window, the app and the daemon stop with no question.

To listen with the apps closed, start the daemon yourself, in its own terminal or in a tmux pane:

```bash
tomeshelf-cli serve
```

Then the apps attach to that daemon and do not start one. When you close an app, playback continues. When you open it again, it shows what plays. To stop the daemon, press `Ctrl-C` in its terminal.

### Update

TomeShelf looks for a new release every hour.

- **Desktop app**: when a release is available, the bottom of the sidebar shows **Update to** and the version. Click it. Settings → Updates shows your version and has **Check Now**. The new version starts when you open the app again.
- **Terminal app**: the footer shows the new release. Press `U` (Shift-U) and confirm. The app restarts the daemon and itself on the new version. Playback stops during the restart.

From the command line, with the apps closed:

```bash
tomeshelf-cli update           # install the latest release
tomeshelf-cli update --check   # only tell whether a release is available
```

`tomeshelf-tui --update` and the install command do the same. Each update downloads the release, checks its signature and installs it. These commands only replace the files: an app or a daemon that runs keeps the old version until it starts again.

### Uninstall

First close the apps, and stop each `tomeshelf-cli serve`. Then run:

```bash
curl -fsSL https://raw.githubusercontent.com/Tuareg0xFFFF/TomeShelf-PUB-/main/install.sh | bash -s -- --uninstall
```

This removes the programs, the links and the entries of the app menu. Your data stays. To remove all of it, delete these too:

- `~/.local/share/TomeShelf`: the library and the downloads.
- `~/.config/tomeshelf-cli.plist`: the settings of the daemon, for example autoplay and the sleep timer.
- `~/.config/tomeshelf`: the settings and the themes of the desktop app.
- `~/.local/state/tomeshelf`: the log of the daemon, and the layout of the apps.
- `~/.cache/tomeshelf`: the covers.
- The sign-in tokens: the keyring entries with the label TomeShelf. With no keyring, the tokens are in `secrets.json` in the data directory.

### Release files

Each release has one tarball for each architecture (`bin/`, `VERSION`, `LICENSE` and `share/`), `SHA256SUMS` and `SHA256SUMS.sig`. The updater checks both files. The installer always checks the checksum, and checks the signature when `openssl` is installed.

`tomeshelf-cli help` lists the other commands of the daemon, for example sign-in, sync and the listening sessions.

### Support TomeShelf

TomeShelf for Linux is free. If it is useful to you, you can support its work with a tip on [PayPal](https://paypal.me/tuaregoxffff) or [Ko-fi](https://ko-fi.com/tuaregoxffff). It is optional, and nothing in the apps depends on it.

For help with a problem, see [Support](SUPPORT.md).

---

## Apple

TomeShelf for iPhone, iPad and Mac is on the [App Store](https://apps.apple.com/us/app/tomeshelf/id6761666925). One purchase covers all three.

### iPhone and iPad

These are from an iPad mini.

#### First start

##### Add a server
<img src="screenshots/01-add-server.png" width="320" alt="Add Server">

The Add Server window opens on the first start. You can add more than one server.

---

#### Books

##### Home

<img src="screenshots/02-home.png" width="320" alt="Home">

The bottom of the sidebar shows the status and the version of the ABS server, and the version of the app.

<img src="screenshots/03-home-now-playing.png" width="320" alt="Home with mini player">

##### Continue Listening shelf

<img src="screenshots/04-continue-listening.png" width="320" alt="Continue Listening">

<img src="screenshots/05-continue-listening-grid.png" width="320" alt="Continue Listening grid">

##### Book details

<img src="screenshots/06-book-details.png" width="320" alt="Book details">

##### Player

<img src="screenshots/07-player.png" width="320" alt="Player">

The progress bar shows a mark at the start of each chapter.

##### Player — chapters

<img src="screenshots/08-player-chapters.png" width="320" alt="Player chapters">

##### Listening stats

<img src="screenshots/09-stats.png" width="320" alt="Listening stats">

---

#### Podcasts

##### Podcasts home

<img src="screenshots/10-podcasts-home.png" width="320" alt="Podcasts home">

<img src="screenshots/11-podcasts-home-wide.png" width="320" alt="Podcasts home wide">

##### Latest episodes

<img src="screenshots/12-latest-episodes.png" width="320" alt="Latest episodes">

##### Episode player

<img src="screenshots/13-episode-player.png" width="320" alt="Episode player">

##### Episode notes

<img src="screenshots/14-episode-notes.png" width="320" alt="Episode notes">

##### Podcasts with the mini player

<img src="screenshots/15-podcasts-now-playing.png" width="320" alt="Podcasts with mini player">

##### Podcasts library

<img src="screenshots/16-podcasts-library.png" width="320" alt="Podcasts library">

##### Podcast detail

<img src="screenshots/17-podcast-detail.png" width="320" alt="Podcast detail">

##### Podcast favorites

<img src="screenshots/18-favorites.png" width="320" alt="Favorites">

##### Podcast search

<img src="screenshots/19-add-podcast-search.png" width="320" alt="Add podcast search">

Search for new podcasts in the app.

<img src="screenshots/20-add-podcast-detail.png" width="320" alt="Add podcast details">

---

#### Search

##### Library search

<img src="screenshots/21-search.png" width="320" alt="Library search">

One search finds books and podcasts: here, it finds the books and the podcasts of Sean Carroll.

---

### iPhone Duo

These are from the iPhone Duo simulator. First the folded outer screen, then the inner screen, open like a book. On the inner screen, the player uses both pages.

<table>
<tr><td align="center" width="50%"><img src="screenshots/iphone-duo/books-01-home-folded.png" width="300" alt="Folded — Home"><br><b>Folded — Home</b></td><td align="center" width="50%"><img src="screenshots/iphone-duo/player-book-folded.png" width="300" alt="Folded — Player"><br><b>Folded — Player</b></td></tr>
<tr><td align="center" width="50%"><img src="screenshots/iphone-duo/books-01-home-unfolded-sidebar.png" width="440" alt="Unfolded — Home with sidebar"><br><b>Unfolded — Home with sidebar</b></td><td align="center" width="50%"><img src="screenshots/iphone-duo/books-01-home-unfolded.png" width="440" alt="Unfolded — Home"><br><b>Unfolded — Home</b></td></tr>
<tr><td align="center" width="50%"><img src="screenshots/iphone-duo/player-book-unfolded.png" width="440" alt="Unfolded — Player"><br><b>Unfolded — Player</b></td><td align="center" width="50%"><img src="screenshots/iphone-duo/player-podcast-unfolded.png" width="440" alt="Unfolded — Episode player"><br><b>Unfolded — Episode player</b></td></tr>
<tr><td align="center" width="50%"><img src="screenshots/iphone-duo/podcasts-01-home-unfolded-sidebar.png" width="440" alt="Unfolded — Podcasts home"><br><b>Unfolded — Podcasts home</b></td><td align="center" width="50%"><img src="screenshots/iphone-duo/podcasts-02-library-unfolded-sidebar.png" width="440" alt="Unfolded — Podcasts library"><br><b>Unfolded — Podcasts library</b></td></tr>
<tr><td align="center" width="50%"><img src="screenshots/iphone-duo/podcasts-03-discover-unfolded.png" width="440" alt="Unfolded — Discover"><br><b>Unfolded — Discover</b></td></tr>
</table>

## License

The source code of TomeShelf is not public. The MIT license in [LICENSE](LICENSE) covers the release files of TomeShelf for Linux.
