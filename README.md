<p align="center">
  <img src="assets/icon/grdp-512.png" alt="gRDP icon" width="128">
</p>

# gRDP

gRDP is a Remote Desktop (RDP) server for the **Mac**, with previews for
**Windows** ([Windows](#windows-preview)) and **Ubuntu**
([Ubuntu](#ubuntu-preview)). Run it on the computer you want to reach, then
connect from any RDP client on any platform, including the free Microsoft
Remote Desktop apps that come with Windows and are available for the Mac.
You see that computer's own screen, use it with your keyboard and mouse,
hear its sound, and copy and paste text, pictures and files both ways.

Unlike most remote desktop tools, gRDP keeps the connection open while you
log out, sit at the login window, log in again or switch accounts. On the
Mac it lives in the menu bar, and it is one app for the whole Mac. See
[Downloads](#downloads) for every platform.

This guide is for gRDP **0.3.6**. gRDP is in early development: expect rough
edges, and read [Limits and known risks](#limits-and-known-risks) before you
use it on a Mac that matters.

## Contents

1. [What you need](#what-you-need)
2. [Downloads](#downloads)
3. [Install on the Mac](#install-on-the-mac)
4. [Give gRDP its two permissions](#give-grdp-its-two-permissions)
5. [Connect from a Windows PC](#connect-from-a-windows-pc)
6. [The keyboard](#the-keyboard)
7. [The menu bar](#the-menu-bar)
8. [Preferences](#preferences)
9. [Copy and paste](#copy-and-paste)
10. [Sound and microphone](#sound-and-microphone)
11. [One person at a time](#one-person-at-a-time)
12. [Logging in and out over RDP](#logging-in-and-out-over-rdp)
13. [Troubleshooting](#troubleshooting)
14. [Update or uninstall](#update-or-uninstall)
15. [Ubuntu (preview)](#ubuntu-preview)
16. [Windows (preview)](#windows-preview)
17. [Limits and known risks](#limits-and-known-risks)
18. [Credits and license](#credits-and-license)

## What you need

- A Mac with Apple silicon, and an administrator account on it (the
  installer asks for its password). gRDP is made for macOS 27.
- On the PC: Remote Desktop Connection (`mstsc`), which every Windows has.
  Other RDP clients also work.
- The PC and the Mac on the same network, or both on the same Tailscale
  network.

## Downloads

Each release on the [Releases](https://github.com/ai4coo/gRDP/releases)
page has one file per system, and `SHA256SUMS` to check them (see
[CODE-SIGNING-POLICY.md](CODE-SIGNING-POLICY.md)):

| System | File | What it is |
|---|---|---|
| **Mac** (Apple silicon, macOS 27) | `gRDP-<version>.dmg` | A disk image holding the installer `gRDP-<version>.pkg`. Both are signed with our Apple Developer ID and notarized by Apple, so macOS opens them without a warning. See [Install on the Mac](#install-on-the-mac). |
| **Windows** (Windows 11, 64-bit) | `gRDP-<version>-win-x64.zip` | A zip holding the installer `gRDP-<version>.msi`; a **beta**, in releases marked Pre-release. The installer is **not signed** yet, so Windows warns about it, and Smart App Control may block it. No copied files or microphone yet. See [Windows (preview)](#windows-preview). |
| **Ubuntu** (26.04 LTS, 64-bit) | `grdp_<version>_amd64.deb` | A preview package, not signed (check it with `SHA256SUMS`). Install it with `apt`, then run `sudo grdp-setup`. No menu, copied files or microphone yet. See [Ubuntu (preview)](#ubuntu-preview). |

The PC you connect **from** needs nothing from us: Remote Desktop
Connection (`mstsc`) comes with Windows, and other RDP clients work too.

## Install on the Mac

1. Download `gRDP-0.3.6.dmg` from the
   [Releases](https://github.com/ai4coo/gRDP/releases) page of this
   repository and open it. It holds the installer, `gRDP-0.3.6.pkg`.
2. Double-click `gRDP-0.3.6.pkg`. The Mac's Installer opens with a page listing the
   setup steps (the RDP login, then the two permissions below); read it
   and click **Continue**, then **Install**, and give your Mac password
   when it asks. The last page lists the steps that are left. The package is
   signed with our Apple Developer ID and notarized by Apple (see
   [CODE-SIGNING-POLICY.md](CODE-SIGNING-POLICY.md)).
3. On a first install, three small gRDP windows ask for an **RDP user name
   and password** (the password twice). Make up a new pair here; it belongs
   to gRDP only, it is not a macOS account (nothing to create in Users &
   Groups), and it is kept in the Mac's System keychain. It is one login
   for the whole Mac, whoever is logged in. An update keeps the login
   you chose before and does not ask again; to change it, choose
   **Preferences ▸ Set RDP login…** in the gRDP menu.

   How it is used: Remote Desktop Connection on the PC asks for a user name
   and password. Type this gRDP pair there. It lets the PC in and shows it
   the Mac's screen. If nobody is signed in to the Mac, or it is locked,
   that is the Mac's own login window: sign in there with your normal Mac
   account and password, as you would at the Mac. If you
   do not see them, look behind the Installer window. Cancel stops the
   install with nothing changed (the Installer then says the installation
   failed).
4. When the Installer says the installation was successful, you can move the
   package to the Trash.

gRDP listens on port **3389**, the standard RDP port. Change it in the menu
with **Set Port…**. If the Installer says the installation failed, the
reason is in `/Library/Logs/grdp/install.log`. If it says port 3389 is
in use, another program (Ubuntu-style Remote Login, or another RDP server)
holds it: stop that program and open the package again.

Install while you are logged in at the Mac, not over SSH from the login
window: otherwise the login window is served only after the next log in
and log out, or a restart.

The installer puts in place:

- `/Applications/gRDP.app`, the one app;
- a background service that runs as a limited account of its own,
  `_a_grdp` (never as root), and one helper per Mac account and one for
  the login window;
- the RDP login in the System keychain, and a private certificate for the
  connection;
- a small audio plug-in for **gRDP Microphone** in
  `/Library/Audio/Plug-Ins/HAL` (the Mac's sound stops for a moment while
  it is added);
- the uninstaller, in `/Library/Application Support/grdp/a_uninstall.sh`.

After it is installed, gRDP shows in System Settings, General, Login Items
& Extensions as running in the background:

![gRDP in Login Items, running in the background](docs/images/login-items-grdp.png)

## Give gRDP its two permissions

macOS asks for two permissions for gRDP, **once for each Mac account** that
will be used over RDP. Both are in System Settings, Privacy & Security:

| Permission | What it is for | Without it |
|---|---|---|
| **Screen & System Audio Recording** | Sending the screen and the sound | You sign in and see a black or frozen picture, and hear nothing |
| **Device Control and Data Access** | The PC's keyboard and mouse working on the Mac | You see the desktop but cannot type or click |

Right after the install (and the first time gRDP starts in another Mac
account), macOS asks for both. gRDP is then already in both lists, turned
off: turn its switch on in each. You can click **Open System Settings** in
macOS's question, or the first line of the gRDP menu, which says what is
missing (for example "Needs Screen Recording") and opens the right page.
Only if gRDP is not in a list, click **+**, open Applications and choose
**gRDP**.

macOS gives a new permission only to programs started after it was given,
so after turning both on, choose **Restart** in the gRDP menu. The first
line then says "Running, no clients". Then connect again. The login window needs no permission of its own: its
keyboard and mouse go through gRDP's own virtual keyboard and mouse, which
are part of the signed app.

## Connect from a Windows PC

1. Find the Mac's address in the gRDP menu: the line **This device:** shows
   the Mac's name and its address on your network, and **Tailscale:** its
   Tailscale address when Tailscale is running. Click either line to copy
   it. The port is shown after the address only when it is not 3389.
2. On the PC, open **Remote Desktop Connection** (`mstsc`) and type that
   address in **Computer**. Add the port if it is not 3389, for example
   `192.168.1.20:3395`.
3. Click **Connect**. When Windows asks for your credentials, it offers
   your own Windows account first: click **More choices**, then **Use a
   different account**, and type the **RDP user name and password** you
   chose at install, not your Mac password. Windows warns that it
   cannot verify the Mac's certificate: gRDP makes its own certificate at
   install, so this warning is expected. Tick "Don't ask me again" if you
   trust this Mac.
4. You see whatever is on the Mac's screen: the login window, or the
   desktop of the account that is logged in.

Useful Remote Desktop Connection settings (under **Show Options**):

- **Display**: the size you pick here is the size of the picture. With the
  default Display size setting (Scale to fit) the Mac's screen is scaled
  into it.
- **Local Resources, Remote audio, Settings**: "Play on this computer" for
  the Mac's sound; "Record from this computer" if you want the
  [microphone](#microphone).
- **Smart sizing**: Remote Desktop Connection does not tell gRDP when you
  drag its window to a new size, so Windows shows scroll bars. To have the
  picture scale with the window instead, right-click the Remote Desktop
  window's title bar and choose **Smart sizing**. To keep it on, save your
  connection as an `.rdp` file and add the line `smart sizing:i:1` to it
  in Notepad.

To end the session, close the Remote Desktop window. The Mac stays as it
was, logged in or not.

## The keyboard

With **PC swap** on (the default), the PC keyboard works the way a Windows
user expects:

| On the PC keyboard | On the Mac |
|---|---|
| **Ctrl** | **Command** (Ctrl+C copies, Ctrl+V pastes, Ctrl+Q quits, Ctrl+Tab... everywhere, Terminal included) |
| **Windows key** | **Control** |
| **Alt** | **Option** |
| **Ctrl+Alt+End** | **Force Quit Applications** (Command+Option+Escape) |
| Insert | Help |
| Print Screen | F13 |
| Pause | F15 |

Because Ctrl is Command in Terminal too, Ctrl+C there copies. To stop a
program in Terminal (Control+C on a Mac keyboard), press **Windows+C**.

With PC swap off, Ctrl is Control and the Windows key is Command, as on a
Mac keyboard. The setting counts at once, also at the login window.

## The menu bar

gRDP's icon sits in the menu bar: a black G on a rounded square. It is green
![gRDP menu bar icon, green](assets/icon/menubar-g-green-18.png) while gRDP is
running, and gray ![gRDP menu bar icon, gray](assets/icon/menubar-g-grey-18.png)
whenever it is not serving, for example while a permission is missing.

Click it for the menu:

![The gRDP menu, open from the menu bar](docs/images/menu-bar-menu.png)

In outline, with a client connected:

```
● Running, 1 client connected          what gRDP is doing now
This device: Mac-mini (192.168.1.20)   click to copy the address
Tailscale: 100.64.0.5                   click to copy (only with Tailscale)
─────────────
Connected clients ▸                     each client, its address, since when
                                        ("No clients connected" when nobody is)
    192.168.1.30:51234, since 9:42 PM ▸
        Disconnect
─────────────
✓ Start at login
─────────────
Preferences ▸                           see below
Restart
Quit
```

The first line is one of:

- **Running, no clients** / **Running, N clients connected**: all is well.
- **Needs Screen Recording** or **Needs Device Control and Data Access**:
  a permission is missing for this account. Click it.
- **Paused: another account is on screen**: with several accounts logged
  in (fast user switching), gRDP serves the account that is on the Mac's
  screen. This account's menu waits until it is on screen again.
- **Port 3391 is in use; gRDP is on port 3389** (with your numbers): the
  port you chose is held by another program, so gRDP fell back to the port
  it was installed with. Pick a free port with **Set Port…**.
- **Not connected to the gRDP service** or **Stopped**: the background
  service is not running. Try **Restart**, then see
  [Troubleshooting](#troubleshooting).

A line with ⚠ below it shows the last warning and its time, for example a
client that was disconnected because it sent broken data.

**Disconnect** (under the client's name) ends that client's session. The
PC is told it was disconnected and does not reconnect by itself.

**Start at login** decides whether gRDP serves a desktop as soon as an
account logs in, or only after the gRDP app is opened in that login. It is
one setting for the whole Mac. While **Login screen access** is on, Start
at login is always on (ticked and gray), because a remote login would
otherwise end at a frozen picture. With it off, the menu bar icon appears
for a moment at login and then goes; opening gRDP from Applications keeps
it for that one login only.

**Restart** restarts gRDP's service and its part in your account; a
connected client is disconnected and can connect again a few seconds later.
**Quit** ends gRDP in this login: if you are connected remotely you lose
the desktop until gRDP is opened on the Mac again, or until the next login
when Start at login is on. Both ask first while a client is connected.

## Preferences

All other settings are in **Preferences**. Settings with a submenu come
first, then switches, then actions. They change at once and need no
password; the account that is on the Mac's screen changes them for the
whole Mac. **Reset to defaults…** puts every setting back to the defaults
shown here, except the port and the RDP login, which it keeps.

![The gRDP menu with Preferences open](docs/images/menu-preferences.png)

(This picture is from a build before Client microphone was added; it sits under Mute this Mac while connected.)

All of Preferences, with each submenu's choices and the defaults ticked:

```
Preferences ▸
    Video ▸                 H.264  /  ✓ Bitmap only (no GPU encode)
    Display size ▸          ✓ Scale to fit  /  Resize to fit  /  1080p  /  1440p  (check boxes)
    Allowed networks ▸      ✓ Anyone  /  LAN only  /  Tailscale only
    Keep Mac awake ▸        Off  /  While connected  /  ✓ Always
    ─────────────
    ✓ PC swap (Ctrl = Cmd, Win = Control)
      Mute this Mac while connected
      Client microphone
    ✓ Login screen access
    ─────────────
    Set Port: 3389…
    Set RDP login…
    Open log
    Reset to defaults…
    About gRDP
```

### Video

- **Bitmap only (no GPU encode)**, the default: the picture is sent as
  plain pixels. Sharpest text, more network.
- **H.264**: the picture is sent as video made by the Mac's own video
  hardware. Much less network and little of the Mac's processor. Text can
  look a little soft for a moment after it changes, then sharpens.

A change counts from the next connection. A client that cannot show H.264
gets bitmaps, and so does every client if the Mac's encoder fails.

<img src="docs/images/menu-video.png" alt="Preferences, Video" width="480">


### Display size

How the host's screen meets the Remote Desktop window. These work like
Chrome Remote Desktop's two check boxes, plus 1080p and 1440p quick
settings, and
the same on a Mac, a Windows PC and Ubuntu (except Ubuntu's remote login,
whose screen is always made at the window's size):

- **Scale to fit** (on by default): the whole screen is shrunk or enlarged
  to fill the Remote Desktop window, with no scroll bars. The host's shape
  is kept, so when the shapes differ there are gray bars around it. A
  click on the gray does nothing.
- **Resize to fit**: while a client is connected, the host's real screen
  switches to the resolution nearest the client's window, and is put back
  when the client leaves. With **Scale to fit** on as well, that nearest
  resolution is then stretched or shrunk to reach the window's edges. For
  example, a window 2160 pixels wide gets the nearest resolution the host
  has, slightly enlarged.
- **1080p**: like Resize to fit, but always 1920x1080.
- **1440p**: like Resize to fit, but always 2560x1440. A host that has no
  2560x1440 mode gets its nearest one.

Resize to fit, 1080p and 1440p exclude each other; Scale to fit goes with
any of them.

With none checked, the picture is the host's own size, one host pixel to
one client pixel. A change counts at once.

The picture follows the window when you resize it only if your client
tells gRDP the window's new size:

- **Windows App on a Mac** (and Microsoft Remote Desktop): edit the PC,
  then under **Display** turn on **Dynamic resolution** ("Update the
  session resolution on resize" in older versions). With it off, the
  window cannot grow past the host's size and does not shrink the picture.
- **Windows App on Windows**, FreeRDP with `/dynamic-resolution` and
  Remmina tell gRDP by themselves.
- **Remote Desktop Connection** (mstsc) does not tell gRDP when you drag
  its window; turn on its **Smart sizing** (see
  [Connect](#connect-from-a-windows-pc)) and it scales the picture itself.

<img src="docs/images/menu-display-size.png" alt="Preferences, Display size" width="400">

(This picture is from a build before the 2026-12-08 Display size menu.)


### Allowed networks

Who can reach gRDP at all:

- **Anyone** (default).
- **LAN only**: private addresses such as 192.168.x.x and 10.x.x.x.
- **Tailscale only**: Tailscale addresses.

A connection from any other address is closed before it can try to sign in.
Connections from the Mac itself are always allowed. A change counts for new
connections; someone already connected stays connected.

<img src="docs/images/menu-allowed-networks.png" alt="Preferences, Allowed networks" width="400">


### Keep Mac awake

gRDP keeps the Mac from going to sleep by itself so you can always connect:
**Always** (default), **While connected**, or **Off**. The display may
still sleep; it wakes when you connect. Closing a laptop's lid still puts
it to sleep.

<img src="docs/images/menu-keep-awake.png" alt="Preferences, Keep Mac awake" width="400">


### Switches

- **PC swap (Ctrl = Cmd, Win = Control)**: see [The keyboard](#the-keyboard).
  On by default.
- **Mute this Mac while connected**: the Mac's own speakers are muted
  while a client is connected and come back afterwards (a Mac that was
  muted already stays muted). Off by default.
- **Client microphone**: see [Microphone](#microphone). Off by default.
- **Login screen access**: on by default. gRDP shows the Mac's real login
  window, and you can type and click there. Turned off, gRDP shows nothing
  of the login window, and a connection is closed while no account is
  logged in (also while you switch accounts through the login window).

### Actions

- **Set Port…**: gRDP starts listening on the new port at once; someone
  connected stays connected, the next connection uses the new port. If
  another program already holds that port, gRDP keeps the old one and says
  so on the menu's first lines.

  <img src="docs/images/set-port.png" alt="The Set Port dialog" width="280">

- **Set RDP login…**: a new RDP user name and password, used from the next
  sign-in.

  <img src="docs/images/set-rdp-login.png" alt="The Set RDP login dialog" width="280">

- **Open log**: opens your account's log and the service's log in Console.
- **About gRDP**: the version.

## Copy and paste

Copy on the PC, paste on the Mac, and the other way round:

- **Text** is carried as plain text (no formatting).
- **Pictures** are carried as PNG, and to Windows also as a bitmap for
  programs that take nothing else. A picture wider or taller than 8192
  pixels is not carried.
- **Files and folders** copied in Explorer or Finder are pasted as copies,
  at most 1000 files and folders in one copy (a bigger copy is carried
  without its files). Links are left out. A program on the PC that does
  not do file copy over RDP is offered no files. Files from the PC are
  kept on the Mac in `~/Library/Caches/com.geneco.a-grdp/clipboard` until
  your next copy on the PC, and are marked as downloaded, so macOS checks a
  pasted program before it first opens (an item that cannot be marked is
  still pasted).

Limits:

- **16 MB per copy**, all its forms together. What does not fit is left
  out, never cut short. A large picture, such as a full Retina screenshot,
  may go as PNG only, so it pastes into programs that take PNG but not into
  Paint.
- A Mac file or folder with "/" in its name is left out (Windows cannot
  hold such a name). Other names Windows does not allow (`< > " | ? *`, a
  dot or space at the end, names like CON) are offered, but pasting that
  item fails on Windows.
- There is no clipboard at the login window. While the Mac is **locked**,
  you can paste what you copied on the PC into the Mac, but nothing copied
  on the Mac reaches the PC until it is unlocked.
- A copy made on another Apple device (Universal Clipboard) is not passed
  to the PC.
- When you connect, what is already on the PC's clipboard is put on the
  Mac's.

## Sound and microphone

### Sound

What the Mac plays is heard on the PC once an account is logged in (there
is no sound at the login window). The Mac keeps playing through its own
speakers too, unless **Mute this Mac while connected** is on. Sound uses the
Screen & System Audio Recording permission, nothing more.

### Microphone

With **Client microphone** on (it is off at first), the PC's microphone is
heard on the Mac as an input device called **gRDP Microphone**.

1. In Remote Desktop Connection: Show Options, Local Resources, Remote
   audio, Settings, **Record from this computer**.
2. On the Mac: gRDP menu, Preferences, tick **Client microphone**.
3. Connect. While the PC's microphone is passed on, gRDP Microphone is
   listed and becomes the Mac's default input, so apps that use the
   system microphone hear the PC. The input you had before comes back when
   you disconnect or turn the item off (unless you picked another input
   meanwhile), and also after gRDP quits, is updated or stops unexpectedly. An app that has its own microphone
   setting (Zoom, Teams and the like) may need **gRDP Microphone** picked
   there, after you connect.

Only the account on the Mac's screen hears it, and there is none at the
login window. If the network stalls, late sound is dropped rather than
played late.

## One person at a time

gRDP shows the Mac's one screen to **one client at a time**.

- **A newer sign-in takes over.** If you sign in from a second PC, the
  first is disconnected and the second gets the same desktop, with
  everything still open, as on Windows. The first PC shows that another
  connection took over and does not reconnect by itself.
- **Only a completed sign-in takes over.** A connection that has not signed
  in, or used a wrong password, never disturbs the person who is connected.
  After a wrong password, new connections from that same address are
  refused for 2 seconds, so wait a moment before you try again.

Why you may have to wait or try again:

- **30 seconds to sign in.** A connection that has not finished signing in
  after 30 seconds is closed. Connect again.
- **At most four connections at once**: the signed-in client plus three
  still signing in. When all four are taken, a new connection pushes out
  the oldest one that has not signed in.
- **The screen is sent only after sign-in.** The first picture can take a
  moment, and the macOS recording indicator shows only while someone is
  connected.
- **Broken data.** A client that sends 3 bad messages within 2 seconds is
  disconnected, and the menu's ⚠ line says so.

## Logging in and out over RDP

The connection stays open through log out and log in. While the Mac changes
from one to the other, the picture darkens for a moment and then goes on.

At the login window you see the Mac's real login window and can type your
Mac password there with the PC keyboard. After you log in, the desktop of
that account appears in the same Remote Desktop window. With several
accounts logged in, you see whichever account is on the Mac's screen.

## Troubleshooting

| What you see | What to do |
|---|---|
| Black or frozen picture after signing in | Turn gRDP on under Screen & System Audio Recording, run `launchctl kickstart -k gui/$(id -u)/com.geneco.a-grdp.user` on the Mac, connect again. |
| Desktop shows but keys and clicks do nothing | Turn gRDP on under Device Control and Data Access, then the same `launchctl` line. |
| Remote Desktop cannot reach the Mac | Check the address and port in the gRDP menu, check **Allowed networks**, and that the Mac is awake and on the network. |
| Closed right after signing in | **Login screen access** is off and nobody is logged in to the Mac, or another PC just signed in and took over. |
| Wrong user name or password | Use the RDP login chosen at install, not your Mac password. Change it with **Set RDP login…**. |
| "Port 3391 is in use; gRDP is on port 3389" in the menu | Another program holds the port you chose; gRDP fell back to the port it was installed with. Pick a free port with **Set Port…**. |
| Scroll bars after resizing the Remote Desktop window | Use Smart sizing (see [Connect](#connect-from-a-windows-pc)). |

Logs are in `/Library/Logs/grdp/` (`net.log` for the service, `lw.log`
for the login window, `install.log` for the installer package) and `~/Library/Logs/grdp/user.log` (your account).
**Open log** in Preferences opens `user.log` and `net.log` in Console. gRDP never logs which keys you press.
A log that reaches 4 MB is moved to the same name with `.old` added (replacing
the earlier `.old`) and starts again empty, so each log takes at most about 8 MB.

## Update or uninstall

**Update:** download the new package and open it as in
[Install](#install-on-the-mac). There is no need to uninstall first, and the
RDP login, permissions, settings and port are kept: no login windows this
time. Do it at the Mac, or expect the RDP connection to drop while it
reinstalls.

**Uninstall:** in Terminal, run:

```
sudo "/Library/Application Support/grdp/a_uninstall.sh"
```

This removes the app, the service, its account, the RDP login, the
settings and gRDP Microphone, and keeps the logs and the two permissions.
To remove those too:

```
sudo "/Library/Application Support/grdp/a_uninstall.sh" --purge
```

## Ubuntu (preview)

gRDP is being ported to **Ubuntu 26.04 LTS** (GNOME on Wayland), with the
same keyboard mapping idea. It is a preview: download
`grdp_<version>_amd64.deb` from the release page and install it, then
choose the RDP login and start gRDP:

```
sudo apt install ./grdp_<version>_amd64.deb
```

```
sudo grdp-setup
```

`grdp-setup` asks for the RDP user name and password (what you type into
Remote Desktop Connection). Later versions install over it and keep your
login and port. There is no menu yet: settings live in
`/var/lib/grdp/settings.env`. To remove gRDP, with its settings and
RDP login:

```
sudo apt remove grdp
```

**Remote login (the default).** As with Ubuntu's own Remote Login, each
client that signs in to gRDP gets a login screen of its own, drawn at the
size of its window. Sign in there with your Ubuntu password and your
desktop opens as a remote session at that size. Nothing shows on the
computer's own screen. When you disconnect, your desktop keeps running; the
next connection shows a new login screen, and signing in there brings you
back to it. A login screen you leave without signing in is closed. If the
login manager cannot make a login screen (an Ubuntu older than 26.04, or
GDM not running), the client is disconnected. If you are already signed
in at the computer itself, GNOME asks whether to end that session first.

gRDP's own account may ask the login manager (GDM) for these login screens
and read its list of them, and nothing else (a D-Bus policy file,
`/etc/dbus-1/system.d/com.geneco.a-grdp.conf`). Ubuntu's own Remote Login
has the same permission.

gRDP can instead show the computer's own screen, for a desktop that is
already signed in there (`sudo A_DESKTOP=physical grdp-setup`). GNOME
does not allow sharing its physical login and lock screens, so that way
needs someone signed in and the screen unlocked.

- Ubuntu's own Remote Login (gnome-remote-desktop) also uses port 3389,
  so only one of the two can have that port. To keep Ubuntu's, give gRDP
  another port: `sudo A_PORT=3390 grdp-setup`.
- Keep awake: by default gRDP keeps the computer from sleeping, so a
  client can always connect. `A_KEEP_AWAKE=while-connected` or
  `A_KEEP_AWAKE=off` in the settings file changes that. A polkit rule,
  `/etc/polkit-1/rules.d/50-grdp.rules`, lets only gRDP's own service
  block sleep. While the block is held, choosing Suspend in GNOME or
  pressing the power button asks for an administrator's password; closing
  a laptop's lid still suspends it.
- Display size: in the settings file, `A_SCALE=on` or `off` (Scale to
  fit, on by default) and `A_SIZING=own` (the default), `client` (Resize
  to fit), `1080p` or `1440p`, as described under [Display size](#display-size).
- Works today: remote login, the screen of a logged-in account, keyboard
  and mouse, text and picture copy and paste, and sound.
- Keys: Ctrl stays Ctrl, the Windows key is Super, Alt is Alt, and
  Ctrl+Alt+End is Ctrl+Alt+Delete. In a terminal, Ctrl works like a Mac's
  Command (Ctrl+C copies, Ctrl+V pastes) and the Windows key is the
  terminal's Ctrl (Windows+C stops a program).
- Not yet: copied files, the microphone, the menu.

## Windows (preview)

gRDP runs on **Windows 11** (Home and Pro, 64-bit) as a **beta**: its
installer is in the releases marked Pre-release. It works like the Mac
version: one RDP login for the whole PC, and the connection stays open
through the Windows sign-in screen, the lock screen, Ctrl+Alt+Delete and
the administrator (UAC) prompts.

**Install.** Unzip `gRDP-<version>-win-x64.zip`, run the `gRDP-<version>.msi` inside it, and allow the administrator
prompt. The installer is not signed yet (see
[CODE-SIGNING-POLICY.md](CODE-SIGNING-POLICY.md)), so check it against
`SHA256SUMS` first. Windows SmartScreen then says it is from an unknown
publisher: choose **More info**, then **Run anyway**.

If **Smart App Control** is on (Windows Security > App & browser control),
Windows blocks the unsigned installer outright, with no Run anyway. The
only way past it is to turn Smart App Control off, and on many PCs it
cannot be turned on again without resetting Windows; decide that for
yourself, or wait for a signed release.

Setup asks nothing: it installs gRDP in `C:\Program Files\gRDP`, adds
two background services (**gRDP** and **gRDP Launcher**) and a firewall
rule for gRDP only, and starts them.

**Choose the RDP login.** When setup finishes, the **gRDP RDP login**
window opens by itself: type the user name and password that you will
type into Remote Desktop Connection, and click OK. A **G** appears in the
notification area (next to the clock; it may be under the **^** arrow).
Until a login is set it is gray and its first line says **Needs an RDP
login**, and nobody can sign in. If you closed the window, click the
**G**, choose **Set RDP login…**, and set it there.

**Connect.** In Remote Desktop Connection on another PC, type this PC's
address and click **Connect**. When Windows asks for your credentials, it
offers that PC's own account first: click **More choices**, then **Use a
different account**, and type the same user name and password you set in
the **gRDP RDP login** window. No
administrator password is asked: only the account signed in at the PC's
own screen can change gRDP's settings.

**Port.** gRDP uses port 3389. If Windows' own Remote Desktop is on (it
uses 3389 too), the installer gives gRDP port 3390 instead. To change the
port later, click the icon and choose **Set Port**.

**The menu** is the same as the Mac's, with "PC" for "Mac". The G is
green while gRDP is running and gray when it needs something. Not on
Windows: PC swap, the microphone and muting the PC's speakers. **Quit**
closes the icon until you next sign in (gRDP's service keeps running, but
your desktop is not shown while the icon is closed); open it again from
**gRDP** in the Start menu. With **Start at login** off, the icon does not
open by itself when you sign in. [Display size](#display-size) works as
on the Mac: Resize to fit, 1080p and 1440p change the PC's screen resolution
only while a client is connected, and put your own back when it leaves.

- Works in this preview: the screen, keyboard and mouse at the sign-in
  and lock screens and in your account, text and picture copy and paste,
  and the PC's sound.
- Keys pass through as they are (Ctrl is Ctrl), and Ctrl+Alt+End opens
  the Ctrl+Alt+Delete screen.
- Not yet: copied files, the microphone, H.264 video.
- Logs: `C:\ProgramData\gRDP\logs` and `logs-system`, and each
  account's `%LOCALAPPDATA%\gRDP\user.log`. **Open log** in the menu
  opens your account's log.
  Each log starts again empty at 4 MB, keeping the one before as
  `<name>.log.old`.

**Remove** gRDP in Settings > Apps > Installed apps > gRDP > Uninstall.
That removes the services, the firewall rule, the RDP login, the
settings and the logs. Installing a newer version over an older one keeps
the login and settings.

## Limits and known risks

gRDP has these limits and safeguards, chosen by its owner:

- The helper that changes a protected setting obeys only gRDP's own signed
  program, run by the account that is on screen.
- Opening the app with Start at login off keeps gRDP for that login only:
  the note it leaves names the login, and a note from an earlier login is
  ignored and removed.
- H.264 video: the encoder may take 15 seconds for one picture. After
  that it counts as failed: gRDP makes a new encoder once, and if that
  one fails or hangs as well, this connection and later ones get plain
  bitmaps until gRDP restarts or H.264 is picked in the menu again.
- Copy and paste: when the PC does not answer a request for part of its
  copy within 15 seconds, that copy is given up, so your next copy works.
  A large picture needs a fast link for that: 16 MB arrive in 15 seconds
  only at about 9 Mbit/s or more, 4 MB at about 2.2 Mbit/s; on a slower
  link such a picture is not carried. Known risk: if the answer still comes
  after the 15 seconds, gRDP cannot tell it from the answer to your next
  copy, so that one next copy can paste on the Mac as garbled text or a
  broken picture. The copy after it is right again.
- Copied files: reading the files of a Finder copy may take 15 seconds in
  all. If it takes longer (a network share that stops answering, iCloud
  Drive still downloading), nothing of that copy is carried and copy and
  paste goes on with your next copy. A file from the PC whose size the PC
  does not state is asked for its size; if it still has none, it is left
  out.

The following were considered and left out on purpose. Their risks are
known and accepted for now, to be looked at again once gRDP runs on all
three systems:

- No administrator's password is asked for when Allowed networks, the
  port, the RDP login, Login screen access or Reset to defaults change.
  Anyone using the logged-in desktop can change them: the person at the
  Mac, the remote RDP user, a standard (non-administrator) account that is
  on screen, and any program with "Device Control and Data Access" that
  can click gRDP's menu.
- The helper and the menu wait for each other without a time limit. If one
  of them hangs, the other waits until it is closed.
- The RDP user name and password have no length limit of gRDP's own.
- Two protected changes made in the same instant are not put in order: one
  of them can be lost. Look at the menu after changing a setting.
- A new port is not tried before it is saved. If another program holds
  that port, gRDP keeps listening on the old one. When gRDP next starts
  and the saved port is still held, it listens on the port it was
  installed with instead; a warning dialog and the menu's first line say
  so. Saving the port again tries it again. If the installed port is held
  too, gRDP cannot start: the Mac is not reachable through gRDP until the
  port is changed at the Mac (run the installer again with a free port).
- Every connection refused by Allowed networks gets its own log line. A
  caller that keeps trying makes `/Library/Logs/grdp/net.log` fill up
  faster, and older lines are lost sooner (the log is capped at 4 MB plus
  one 4 MB `.old` copy).
- Copied files: after you copy files on the Mac and then copy something on
  the PC, a program on the PC that asks again can still get the names and
  sizes (never the contents) of the Mac files it was last offered, also
  while the Mac is locked.
- Each start of the screen capture keeps a few bytes for as long as gRDP
  runs, so that a picture macOS delivers late can never touch freed memory.

## Credits and license

gRDP is our own code. These projects were sources of ideas:

- macrdp, by clintcan (github.com/clintcan/macrdp): an RDP server for macOS.
- Karabiner-DriverKit-VirtualHIDDevice, by pqrs.org: a virtual keyboard and
  mouse for macOS.
- GNOME Remote Desktop: running the network service as a limited account.

During early development gRDP uses the IronRDP library by Devolutions for
the RDP protocol. gRDP carries a copy of its `ironrdp-server` 0.13.0 (MIT or
Apache-2.0) with a few changes by gRDP, listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) with every other library
gRDP uses.

License: MIT + Commons Clause. See [LICENSE](LICENSE). Licensor: Take Two
Partners, LLC. See also [PRIVACY.md](PRIVACY.md) and
[CODE-SIGNING-POLICY.md](CODE-SIGNING-POLICY.md).
