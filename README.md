# SpinTux 🐧

[Download SpinTux v1.0.0](https://github.com/weezerman96/Spintux/releases/latest)

A lightweight Linux terminal application featuring a smoothly rotating 3D Tux penguin, customisable accessories, and multiple rendering backends.

Designed for Linux enthusiasts, terminal customisation, desktop ricing, or anyone who simply wants a spinning penguin in their terminal.

## Preview

<p align="center">
  <img src="media/spintux-loop.gif" alt="SpinTux 3D penguin spinning in a terminal" width="450">
</p>

<p align="center">
  <em>Default SpinTux appearance — no accessories equipped.</em>
</p>

## Features

- Smooth, full-colour 3D rendering.
- Customisable hats, glasses and other accessories.
- Adjustable size, quality and frame rate.
- Kitty, Sixel, half-block, Braille and ASCII rendering support.
- Automatic terminal backend detection.
- Accessory compatibility checking to prevent overlapping hats.
- Lightweight, native executable.
- Interactive animation controls.

## Installation

Download the latest release, extract it and run the installer:

```bash
tar -xzf spintux-1.0.0.tar.gz
cd spintux-1.0.0
./install.sh
```

### Enable the `spintux` command globally

Add the installation directory to your PATH so SpinTux can be launched from any directory.

**Bash:**

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

**Zsh:**

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

**Fish:**

```fish
fish_add_path ~/.local/bin
```

You can skip this step if `~/.local/bin` is already in your PATH.

Once installed, simply run:

```bash
spintux
```

## Usage

Launch Tux in his default appearance:

```bash
spintux
```

### Accessories

Customise your penguin using command-line arguments:

```bash
spintux --christmas
spintux --sunglasses
spintux --christmas --sunglasses
spintux --beanie --headphones
spintux --top-hat --monocle
spintux --cowboy-hat
```

Only compatible accessories can be combined.

### Additional options

```bash
spintux --random
spintux --ascii
spintux --size large --fps 60
spintux --quality ultra
```

For the full list of available commands, run:

```bash
spintux --help
```

## Controls

| Key | Action |
|---|---|
| Space | Pause or resume rotation |
| R | Reverse rotation direction |
| Q | Exit SpinTux |

## Compatibility

SpinTux is designed for Linux. The included precompiled executable targets x86-64 systems.

For the best visual experience, use a terminal emulator supporting the Kitty graphics protocol. Alternative rendering backends are available for terminals without native graphics support.

## Uninstallation

To remove SpinTux, run:

```bash
~/.local/share/spintux/uninstall.sh
```    weezerman96
    Spintux

Repository navigation

    Code
    Issues
    Pull requests
    Agents
    Actions
    Projects
    Wiki
    Security and quality
    Insights
    Settings

Files
tT

    media
    README.md

    Spintux

/
in
main

    Edit
    Preview

Indent mode
Indent size
Line wrap mode
Editing README.md file contents
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
# Spintux
# SpinTux 🐧

A lightweight Linux terminal application that renders a smoothly rotating 3D Tux penguin, complete with customisable accessories and multiple rendering backends.

Designed for Linux enthusiasts, terminal customisation, desktop ricing, or anyone who simply wants a spinning penguin in their terminal.

## Features

- Smooth, full-colour 3D rendering.
- Customisable hats, glasses and other accessories.
- Adjustable size, quality and frame rate.
- Kitty, Sixel, half-block, Braille and ASCII rendering support.
- Automatic terminal backend detection.
- Accessory compatibility checking.
- Lightweight, native executable.
Use Control + Shift + m to toggle the tab key moving focus. Alternatively, use esc then tab to move to the next interactive element on the page.
Attach files by dragging & dropping, selecting or pasting them.


## Credits

- Original 3D Tux model by Andy Cuccaro, licensed under CC BY 4.0.
- Tux, the Linux mascot, originally created by Larry Ewing.

---

**Because every Linux rice deserves a spinning penguin.** 🐧
