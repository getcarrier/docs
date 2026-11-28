# Carrier documentation

New here? Start with [Getting started](getting-started.md): create a board, call in, become the
sysop and add a menu option, in about ten minutes.

## Learn

| Page | What it covers |
|---|---|
| [Getting started](getting-started.md) | Install, first call over telnet, SSH and the web, renaming the board, a first module |
| [Architecture](architecture.md) | One process with one fiber per caller, discovery, the connection lifecycle, nodes and shared state |

## Build your board

| Page | What it covers |
|---|---|
| [Configuration](configuration.md) | Every config object, field, default and environment variable; the connection pipeline |
| [Menus](menus.md) | Defining menus, options and actions, lightbars, menus drawn from art, global commands |
| [Modules](modules.md) | Writing a feature, what `handle()` receives, the `Terminal` API, widgets |
| [Art, pipe codes and display codes](art.md) | File formats, SAUCE, iCE colours, every pipe and display code, views, colour modes |
| [Themes](themes.md) | Theme folders, `theme.php` strings, art lookup, adding a theme |
| [Access conditions](acs.md) | ACS syntax and every built-in check, adding your own |
| [Doors](doors.md) | Native `#[Door]` games, external programs, DOOR.SYS, DOOR32.SYS, DORINFO*n*.DEF and CHAIN.TXT |
| [File areas](files.md) | Browsing, downloading and uploading files; local and S3 stores; limits, ratios and approval |
| [Data](data.md) | Models, migrations, seeders, the query forms in use, events |
| [Kits and the starter project](kits.md) | Creating a board, `php carrier install`, the bundled kits, writing an installer, how the repository is laid out |

## Run it

| Page | What it covers |
|---|---|
| [Transports](transports.md) | Telnet, SSH, rlogin and the web terminal, protocol by protocol; the terminal probe |
| [Console](console.md) | Every `php carrier` command and its options |
| [Deployment](deployment.md) | systemd, ports, host keys, discovery cache, reverse proxies, backups, upgrades |
| [Testing](testing.md) | The Pest suite, its helpers, and writing unit and telnet feature tests |

## Background

| Page | What it covers |
|---|---|
| [Research notes](research.md) | The BBS conventions Carrier follows and where they come from |

## Screenshots

Every image in [`images/`](images/) comes from the real web terminal, driven by
[`tools/screenshots/capture.sh`](../tools/screenshots/capture.sh) against a seeded demo board. Run
it again after changing art or modules. It needs the `browse` CLI with its Chrome extension, and
ImageMagick for the tour GIF.

| | | |
|---|---|---|
| ![Connect screen](images/connect.png) | ![Login matrix](images/matrix.png) | ![Login](images/login.png) |
| ![Logon](images/logon.png) | ![Bulletin](images/bulletin.png) | ![Oneliners](images/oneliners.png) |
| ![Last callers](images/last-callers.png) | ![Main menu](images/main-menu.png) | ![Main menu, amber theme](images/main-menu-amber.png) |
| ![Message list](images/messages.png) | ![Reading a message](images/message-read.png) | ![Full-screen editor](images/editor.png) |
| ![E-mail inbox](images/mail.png) | ![Reading a letter](images/mail-read.png) | ![Teleconference](images/teleconference.png) |
| ![Door menu](images/doors.png) | ![Glowcrawl](images/glowcrawl.png) | ![Viper](images/viper.png) |
| ![Hi-Lo](images/hilo.png) | ![Who's online](images/whos-online.png) | ![Voting booth](images/voting.png) |
| ![User list](images/user-list.png) | ![System info](images/system-info.png) | ![Settings](images/settings.png) |
| ![Sysop user editor](images/sysop-users.png) | ![Editing a user](images/sysop-user.png) | ![Goodbye](images/goodbye.png) |
