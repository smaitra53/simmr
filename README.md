# simmr

A simple GTK frontend for controlling display brightness

## Features

- Adjust display brightness from a graphical interface

- Displays the current brightness level

## Motivation

The Cinnamon power/brightness applet cannot set my Samsung laptop's display to its lowest brightness level, hence this endeavor

## Requirements

- GTK 4
- Python 3.10+
- PyGObject
- brightnessctl

**Note:** 
You might need to add user to video the group to run the app without requiring root privileges:

```bash
sudo usermod -aG video "$USER"
```

## Installation

Clone the repository:

```bash
git clone https://github.com/smaitra53/simmr.git
cd simmr
```

Install the required dependencies using your distribution's package manager.

For Debian/Ubuntu:

```bash
sudo apt install python3-gi python3-gi-cairo gir1.2-gtk-4.0
```

For other distributions, consult [PyGObject documentation](https://pygobject.gnome.org/getting_started.html)

Then run:

```bash
chmod +x simmr
mkdir -p ~/.local/bin
cp simmr ~/.local/bin/
mkdir -p ~/.local/share/applications
cp display-brightness.desktop ~/.local/share/applications
```

**Note:** Make sure ~/.local/bin is in path.

## Usage

Launch the application and adjust the brightness slider (spin button for granular control) to the desired level.

Click **Apply** to send the new brightness value to the display.

