[![License](https://img.shields.io/badge/License-GPL%20v2-blue.svg)](https://gitlab.xfce.org/apps/xfce4-mixer/-/blob/master/COPYING)

# xfce4-mixer

xfce4-mixer is a volume control application for the
[Xfce](https://www.xfce.org/) desktop environment.

It includes a mixer application to adjust the volume of the tracks of your
sound cards, and a plugin for the Xfce panel to quickly change or mute the
volume of a single track, optionally through the multimedia keys of your
keyboard. ALSA, PulseAudio, sndio and OSS (FreeBSD only) are supported.

----

### Homepage

[xfce4-mixer documentation](https://docs.xfce.org/apps/xfce4-mixer/start)

### Changelog

See [NEWS](https://gitlab.xfce.org/apps/xfce4-mixer/-/blob/master/NEWS) for
details on changes and fixes made in the current release.

### Source Code Repository

[xfce4-mixer source code](https://gitlab.xfce.org/apps/xfce4-mixer)

### Download a Release Tarball

[xfce4-mixer archive](https://archive.xfce.org/src/apps/xfce4-mixer)
    or
[xfce4-mixer tags](https://gitlab.xfce.org/apps/xfce4-mixer/-/tags)

### Installation

From source code repository:

    % cd xfce4-mixer
    % meson setup build
    % meson compile -C build
    % meson install -C build

From release tarball:

    % tar xf xfce4-mixer-<version>.tar.xz
    % cd xfce4-mixer-<version>
    % meson setup build
    % meson compile -C build
    % meson install -C build

### Uninstallation

From source code repository or tarball:

    % ninja uninstall -C build

### Reporting Bugs

Visit the [reporting bugs](https://docs.xfce.org/apps/xfce4-mixer/bugs) page to
view currently open bug reports and instructions on reporting new bugs or
submitting bugfixes.
