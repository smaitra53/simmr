# simmr

A simple GTK frontend for controlling display brightness and enabling/disabling display touch input

## Features

- Adjust display brightness from a graphical interface

- Displays the current brightness level

- Toggle the display's touch input on or off

## Motivation

The Cinnamon power/brightness applet cannot set my Samsung laptop's display to its lowest brightness level, hence this endeavor

## Requirements

- GTK 4
- Python 3.10+
- PyGObject
- brightnessctl
- xinput

**Note:**
You might need to add your user to the `video` group to run the app without requiring root privileges:

```bash
sudo usermod -aG video "$USER"
```

Log out and back in for the group change to take effect.

**Note:**
The touch input toggle works only in an X11 session (not Wayland).

## Installation

Clone the repository:

```bash
git clone https://github.com/smaitra53/simmr.git
cd simmr
```

Install the required dependencies using your distribution's package manager.

For Debian/Ubuntu:

```bash
sudo apt install python3-gi python3-gi-cairo gir1.2-gtk-4.0 brightnessctl xinput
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

**Note:** Make sure `~/.local/bin` is in your `PATH`.

### Updating

After pulling new changes, copy `simmr` to `~/.local/bin` again:

```bash
git pull
cp simmr ~/.local/bin/
```

### Uninstalling

```bash
rm ~/.local/bin/simmr
rm ~/.local/share/applications/display-brightness.desktop
```

## Usage

**Note:** The app runs from the installed copy at `~/.local/bin/simmr`. When changing `BACKLIGHT_DEVICE` or `TOUCH_DEVICE` below, edit that file, or edit `simmr` in the repository and copy it to `~/.local/bin` again.

Launch the application and adjust the brightness slider (spin button for granular control) to the desired level.

Click **Apply** to send the new brightness value to the display. If the brightness can't be read, the slider is greyed out and a message below it explains why.

The backlight device is set by `BACKLIGHT_DEVICE` at the top of `simmr` (default `intel_backlight`). If your display uses a different backlight, list the available devices with:

```bash
brightnessctl -l
```

and replace the value of `BACKLIGHT_DEVICE` with the name of the device in the `backlight` class.

Click **Disable Touch Input** / **Enable Touch Input** below the slider to turn the display's touchscreen off or on. The button shows what the next click will do. If the touchscreen can't be found, it shows **Touch Input Unavailable**.

The touchscreen device is set by `TOUCH_DEVICE` at the top of `simmr`. To use a different touchscreen, find its name with:

```bash
xinput list --short
```

and replace the value of `TOUCH_DEVICE` with it.

## License

Released under the MIT License. See [LICENSE](LICENSE).
