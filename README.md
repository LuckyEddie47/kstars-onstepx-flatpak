# KStars + INDI with the OnStepX drivers, as a Flatpak

A Flatpak of KStars 3.8.6 built against INDI 2.2.6.1 with the OnStepX drivers merged in
(`onstepx-2.2.6.1` branch of LuckyEddie47/indi). It includes the indi-3rdparty v2.2.6.1 drivers
for ZWO (cameras, EFW, EAF, CAA, ST4), Player One, SVBony and OCS. GitHub Actions builds it for
aarch64 (Raspberry Pi OS 64-bit) and x86_64 on native runners.

The manifest started from Flathub's `org.kde.kstars`. Changes from it:
- INDI comes from the OnStepX branch instead of the release tarball.
- Only the drivers above are built, not all of indi-3rdparty.
- Sentry crash reporting is off.

The app ID is still `org.kde.kstars`, but on its own branch, `onstepx`. It can be installed alongside
Flathub's KStars (branch `stable`), and both use the same settings in `~/.var/app/org.kde.kstars`.

## Getting a build

Every push to `main` builds both architectures; "Run workflow" on the Actions tab builds without
a push. The first build takes a few hours. Later ones reuse the build cache and rebuild only what
changed. Each finished run has artifacts `kstars-onstepx-aarch64.flatpak` and
`kstars-onstepx-x86_64.flatpak`, each a zip holding `kstars-onstepx.flatpak`.

## Installing on the Pi

Install Flatpak and add Flathub, which supplies the KDE runtime (once):

    sudo apt install flatpak
    flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo

Then install the bundle (unzipped from the aarch64 artifact):

    flatpak install --user ./kstars-onstepx.flatpak

Run it with:

    flatpak run org.kde.kstars//onstepx

After the next login it's also in the menu.

The Flatpak runs in a sandbox, so it leaves any KStars or INDI already installed on the Pi alone.
- **Shared with the other INDI:** the INDI driver settings in `~/.indi`. Back them up first:
  `cp -a ~/.indi ~/.indi-backup`.
- **Kept apart from the other KStars:** KStars' settings and data, which are in
  `~/.var/app/org.kde.kstars`. It starts with fresh settings.
- **Shared with the other KStars:** the astrometry index files in `~/.local/share/kstars/astrometry`
  (read-write, so index files downloaded by either KStars land in the same place). The Flatpak looks
  in its own data folder by default, so add this folder once: Ekos > Align > Options... >
  StellarSolver > Index Files, add `/home/<user>/.local/share/kstars/astrometry`. If the index files
  are somewhere else, grant that folder instead:
  `flatpak override --user --filesystem=<folder> org.kde.kstars`.
- **Camera udev rules:** the Flatpak doesn't install them, so the camera rules must be on the Pi
  itself. If an earlier INDI install put the ZWO, Player One and SVBony rules there, nothing more is
  needed (`ls /lib/udev/rules.d /etc/udev/rules.d | grep -iE 'asi|player|svbony'`).

For an INDI server without KStars, use the indiserver inside the Flatpak:

    flatpak run --command=indiserver org.kde.kstars//onstepx -v indi_onstepx indi_asi_ccd

To remove it: `flatpak uninstall --user org.kde.kstars//onstepx`.

## Updating INDI / OnStepX

The manifest pins INDI to a commit, so the build is reproducible and the build cache is refreshed when it
changes. After pushing new work to the `onstepx-2.2.6.1` branch of LuckyEddie47/indi, put its
commit hash in the `indi` module's `commit` in `org.kde.kstars.json` and push here.

To move to a newer INDI release, merge onstepx onto the new tag in a new branch. Then update the
`indi` source, and the indi-3rdparty archive URL and sha256 in the `indi-3rdparty-*` modules, to
match.

## Building locally

    flatpak run org.flatpak.Builder --user --install-deps-from=flathub --force-clean \
        --repo=repo build org.kde.kstars.json

That builds for the machine's own architecture. An aarch64 build on an x86_64 machine runs under
qemu and takes more than a day, which is why the Actions build exists.
