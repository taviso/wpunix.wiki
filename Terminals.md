It can be tricky to get some terminals working perfectly with WordPerfect, this page contains configuration tips and troubleshooting steps.

# Features Supported

| Terminal                   |[🖥️](# "Basic text display functional.")|[🖨️](# "Major attributes displayed.")|[🖼️](# "Graphics features supported.")|[🖱️](# "Mouse input supported.")|[⌨️](# "Important key bindings functional.")|[🌎](# "i18n input/display working.")
|----------------------------|----|-----|----|-----|----|---
| XTerm                      | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ 
| Konsole                    | ✅ | ✅ | ✅ | [👷](# "Could be made to work") | ✅ | ✅
| Urxvt                      | ✅ | ✅ | ❌ | ✅ | ✅ | ✅
| Gnome Terminal             | ✅ | ✅ | ❌ | ✅ | ✅ | ✅
| Windows Terminal           | [⚠️](# "Only working in Beta/Preview") | ✅ | ❌ | [👷](# "Could be made to work") | ✅ | ✅
| GNU Screen                 | ✅ | ✅ | ❌ | ❌ | ✅ | ✅

# Configuration

## XTerm

XTerm is the gold standard and recommended terminal for use with WordPerfect. It's highly compatible, configurable and feature rich.

## GNU screen

GNU screen works well, but requires `Background Color Erase`, which is not enabled by default.

## Gnome Terminal

Gnome Terminal works perfectly, but does not support sixels.

## Windows Terminal

The stable version of Windows Terminal does not work reliably, because of missing IRM emulation (Insert Replace Mode).

Windows Terminal Preview, available from the Windows Store, does appear to be functional.

## Urxvt

Urxvt works perfectly, but does not support sixels.

# Graphics

There are only two features that can use graphics, *View Document* <kbd>Shift</kbd>+<kbd>F7</kbd>,<kbd>6</kbd> and the *Equation Editor*, <kbd>Alt</kbd>+<kbd>F9</kbd>,<kbd>6</kbd>,<kbd>1</kbd>,<kbd>9</kbd>. In both cases, if graphics are not available they support a basic text fallback mode that uses ASCII art and line drawing.

# Supported Terminals

Not all terminals support graphics, and even those that do might not understand any of the graphics formats supported by WordPerfect.

The recommended graphics format is [sixels](https://en.wikipedia.org/wiki/Sixel) -- some terminals call this VT340 emulation.

## Testing Sixels

Here is how to check if sixels are enabled in your terminal. First, install [ImageMagick](https://imagemagick.org/index.php).

| Distribution     | Command
|------------------|-----------------------------
| Debian / Ubuntu  | `apt install imagemagick`
| RedHat / Fedora  | `yum install ImageMagick`

Now type `convert -resize 320 rose: sixel:-`.

If you see a picture of a rose, your terminal does support sixels and is ready to enable graphics.

[[ https://user-images.githubusercontent.com/123814/186718703-78fb1adb-fb5f-4869-a871-df585e1222e7.png | width = 800px ]]

If you don't see a rose, then move onto Configuration.

## Terminal Configuration

### XTerm

XTerm has very good sixel support, but it's not enabled by default.

Add the following line to your `~/.Xresources` file, and then execute `xrdb -merge ~/.Xresources` to apply your changes.

```
XTerm.vt100.decTerminalID: vt340
```

You will need to open a new XTerm window, and then try the rose test again.

#### Advanced XTerm Options

In order to scale images to the full size of your terminal, you need to tell WordPerfect how many pixels to draw.

Run the following command:

```
$ xwininfo -size -id $WINDOWID

xwininfo: Window id: 0x1a0000c "xterm"

  Normal window size hints:
      Program supplied size: 499 by 316
      Program supplied minimum size: 25 by 17
      Program supplied base size: 19 by 4
      Program supplied x resize increment: 6
      Program supplied y resize increment: 13
      Program supplied size in resize increments:  83 by 24
      Program supplied minimum size in resize increments: 4 by 1
      Program supplied base size in resize increments:  3 by 0
      Program supplied window gravity: NorthWestGravity
  No zoom window size hints defined
```

The `resize increment` figures are necessary to figure out how many pixels in a character cell, in this case you can see it's 6x13.

Now enter this command:

```
$ printf "%ux%u\n" $((COLUMNS * 6)) $((LINES * 13))
480x312
```

Replace the `6` with your `x resize increment` and the 13 with your `y resize increment`, then use this setting for your `maxGraphicSize` in `~/.Xresources`

```
XTerm*maxGraphicSize:           480x312
```

> FIXME: add instructions for scaling WordPerfect.

##### Other Settings

These settings have been found to improve results for some users:

```
XTerm*privateColorRegisters:    false
```

# Enabling Graphics

In WordPerfect, navigate to `File > Setup > Display` and select `Graphics Screen Type`.

From the list, choose `vt340hi_sixel`

> FIXME: Add gif of enabling this.