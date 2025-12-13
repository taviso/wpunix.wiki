#### Q. Why not just use....?

The number one question anyone ever asks 😃 

##### Vim / Emacs

Vim and Emacs are powerful *Text Editors*, WordPerfect is a *Word Processor*. The fundamental difference between these two applications is that a Word Processor understands the dimensions of the physical page and proportional font geometry. If you're concerned with the layout and appearance of the printed page, then a word processor is the right tool for the job.

There is brief a video demonstrating this [here](https://www.youtube.com/watch?v=K1h9qwBylAg).

##### LaTeX

LaTeX is a *Typesetting System*, not a *Word Processor*. [Quoting](https://www.latex-project.org/about/) the LaTeX authors:

> LaTeX is not a word processor! Instead, LaTeX encourages authors not to worry too much about the appearance of their documents but to concentrate on getting the right content.

The primary advantage of a Word Processor over LaTeX is that you get live, interactive feedback about your document's layout and appearance in your terminal after every single keystroke.

##### WordGrinder

[WordGrinder](http://cowlark.com/wordgrinder/index.html) is more of a "rich text" editor than a conventional word processor, it is designed to be minimal and distraction-free. Conversely, WordPerfect contains many, many powerful features, offering minute control over every aspect of your document.

##### LibreOffice Writer / Google Docs

These are graphical Word Processors that cannot work in a terminal. WordPerfect for UNIX is a terminal application that focuses on efficiency and automation, without sacrificing powerful editing features.

#### Q. How do I insert a hard page break?

Try <kbd>Alt</kbd>+<kbd>Enter</kbd>, or if that keybinding is reserved on your system try <kbd>Esc</kbd>,<kbd>Enter</kbd>.

You can also select `Layout > Align > Hard Page` from the menu.

The WordPerfect documentation refers to <kbd>Ctrl</kbd>+<kbd>Enter</kbd>, but for historical reasons many terminals do not differentiate between <kbd>Enter</kbd> and <kbd>Ctrl</kbd>+<kbd>Enter</kbd>.

If you're using XTerm and would prefer to use <kbd>Ctrl</kbd>+<kbd>Enter</kbd>, you can work around this by adding a setting like this to your `.Xresources`:

```
XTerm*vt100.translations: #override            \n\
    ! ^<Key>Return:       string("\033\015")   \n
```

#### Q. I have created two columns but cannot move between them?

To move between columns press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>←</kbd> or <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>→</kbd>.

Alternatively, you can use <kbd>Ctrl</kbd>+<kbd>Home</kbd> followed by the direction of the column you want to move to.

If that still doesn't work, the column might not exist yet. Insert a hard page break in the first column to force the next column to be created, <kbd>Alt</kbd>+<kbd>Enter</kbd>. You can always remove the break later if necessary, using *Reveal Codes* to find it.

#### Q. How do I enable graphical Print Previews, or the graphical Equation Editor?

You must be using a terminal that supports [sixels](https://en.wikipedia.org/wiki/Sixel). For example, XTerm, with [decTerminalID](https://invisible-island.net/xterm/manpage/xterm.html#VT100-Widget-Resources:decTerminalID) set to `vt340`.

See [[Terminals#Graphics]] for further instructions.

#### Q. I've used WordPerfect in the past, why is it not as blue as I remember?

The DOS versions of WordPerfect used a white-on-blue color scheme by default, whereas the UNIX version uses [default](https://invisible-island.net/ncurses/man/default_colors.3x.html) colors.

If you prefer the DOS look, set the `BG` column to all `f` in `File > Setup > Display > Colors`.

Note that WordPerfect supports per-document colors. If you want the same colors applied to all documents, press <kbd>Shift</kbd>+<kbd>F3</kbd> while on the Color screen.

#### Q. How do I use bullet points?

Enable Bullet numbering, `Tools > Define > Bullets`, then switch on Outline mode, `Tools > Outline > On`.

> Tip: You can also just enter a bullet (●) character with <kbd>Ctrl</kbd>+<kbd>V</kbd>,<kbd>\*</kbd>,<kbd>\*</kbd>.

#### Q. I get an error like `File not found -- altx.wpm`, is this a bug?

No, the <kbd>Alt</kbd>- keys are reserved for "Quick Macros", but you haven't defined one.

You can bind them to any function or macro you like. For example, if there is a function you use regularly but it's inconveniently deep in a menu.

Perhaps you like to use bullet points, you could bind them to <kbd>Alt</kbd>+<kbd>B</kbd> like this:

1. Select `Tools > Macro > Define`.
2. Name it `altb`, and enter `Enable Bullets` as the description.
3. You should see `Macro Def` blinking. Enter <kbd>Esc</kbd><kbd>=</kbd><kbd>t</kbd><kbd>d</kbd><kbd>b</kbd><kbd>Enter</kbd><kbd>o</kbd><kbd>o</kbd><kbd>Enter</kbd>. *(Note: The <kbd>o</kbd> keys are lowercase letter o, not zeroes)*
4. Press <kbd>Ctrl</kbd>+<kbd>F10</kbd> to end the macro.

You can now turn on bullets by pressing <kbd>Alt</kbd>+<kbd>B</kbd>.

> Note: To disable bullets, use `Tools > Outline > Off`.

#### Q. I do not like the mouse, how do I disable it?

Mouse support changes how the *PRIMARY* selection buffer works in terminals.

This is required so that the terminal can differentiate between a *click* operation and a clipboard operation. In most terminals, you hold <kbd>Shift</kbd> to indicate you are trying to select or paste text.

If you find this an annoyance, there are two options.

1. In XTerm you can toggle mouse support on and off at runtime.

Hold <kbd>Ctrl</kbd>, then **click and hold** the right mouse button. Select the `Allow Mouse Ops` option from the menu.

To disable mouse support by default, add `XTerm*allowMouseOps: false` to your `.Xresources`.

2. Alternatively, add `export WPTERM=xterm-nomouse` to your `.bashrc`.

#### Q. I need typographic or "smart" quotes, how do I enable them?

There is a macro included in the distribution to achieve this.

Navigate to `File > Setup > Keyboard Layout`, and select `Edit` on your layout. If you don't have a layout already, you may need to create one.

Select `Retrieve`, press <kbd>"</kbd> and enter `/opt/wp80/wpmacros/tdquotes.wpm`.

You should now get typographic quotes, <kbd>"</kbd> → <kbd>“</kbd><kbd>”</kbd>.

You can optionally repeat the process with these similar macros:

- For typographic single quotes <kbd>'</kbd> → <kbd>‛</kbd><kbd>’</kbd>, select `Retrieve`, press <kbd>'</kbd> and enter `/opt/wp80/wpmacros/tsquotes.wpm`.
- For typographic emdash <kbd>-</kbd><kbd>-</kbd> → <kbd>—</kbd>, select `Retrieve`, press <kbd>-</kbd> and enter `/opt/wp80/wpmacros/emdash.wpm`.
- For typographic ellipsis <kbd>.</kbd><kbd>.</kbd><kbd>.</kbd> → <kbd>…</kbd>, select `Retrieve`, press <kbd>.</kbd> and enter `/opt/wp80/wpmacros/ellipsis.wpm`.

#### Q. I am using Windows Terminal and inserting text appears to corrupt lines?

This is because Windows Terminal does not correctly emulate hardware IRM (Insert Replace Mode).

As of this writing, this is fixed in **Windows Terminal Preview** (available in the Windows Store), but not the stable release.

You can track progress on this bug [here](https://github.com/microsoft/terminal/issues/1947).

#### Q. Can I edit my macro in a normal editor?

Yes! You can use [mactool](https://github.com/taviso/wpunix/tree/main/macro#mactool), then use any editor you like (vim, emacs, etc).

See [[Macro Programming]].

#### Q. Why do I see small visual glitches when using the sixel driver?

I've received a few reports of this, the cause is unclear.

Here are a few things to test, multiple users have reported that one of these have resolved the issue.

1. If you're using XTerm, try setting [privateColorRegisters](https://invisible-island.net/xterm/manpage/xterm.html#VT100-Widget-Resources:privateColorRegisters) to false.
2. While in the View Document screen, press <kbd>Shift</kbd>+<kbd>F3</kbd> twice.
3. Try using a black background, the equation editor in particular works better with a dark background.
4. In `File > Setup > Display > Colors` try using default colors (`a`) for all attributes.

#### Q. When using GNU screen, the background is sometimes not colored correctly.

You have disabled Background Color Erase, try enabling it with the `defbce` option.

#### Q. Why is the Print Preview/View Document screen so small?

WordPerfect uses an 800x270 resolution by default. That was a good choice for the DEC VT340 Hardware Terminal, but maybe not so good on a modern terminal emulator.

You can make it bigger or smaller with with `grsutil`, see [[Terminals#Graphics]].

#### Q. What image format should I use for graphic figures?

WordPerfect has limited support for modern graphics formats, but you can convert your files to a supported format with ImageMagick.

It might sound odd, but the best supported bitmap format is `XWD`, the format used for screendumps by the standard [xwd(1)](https://en.wikipedia.org/wiki/Xwd) utility.

You can convert any other format to XWD with ImageMagick like this:

```
$ convert -colors 256 yourfile.png xwd:graphic.xwd
```

> Note: The `-colors 256` is important, as WordPerfect will reject anything higher than 8bit color images (lower is fine).

If this is not acceptable because of the reduced color space, you should use *Encapsulated Postscript*, `EPS`.

ImageMagick can convert any image format to EPS without any loss in quality, and WordPerfect will pass the data directly to the printer or output file.

You can rotate and scale EPS images in the graphics editor, but it will just show a placeholder image by default.

If you would like to see a preview image in WordPerfect instead of the placeholder, it is possible to add a thumbnail using a command like this:

```
$ epstool -tg --device tiffgray graphic.eps graphic.eps
```

If you're trying to create graphs using [Lotus 1-2-3](https://github.com/taviso/123elf), simply save them in `.CGM` format from the `/Graph Save` menu, WordPerfect has native support for these files.

#### Q. I accidentally pressed F9, how do I clear the Status prompt?

From WordPerfect Magazine, June 1990:

> Once `End Field` (<kbd>F9</kbd>) is pressed, WordPerfect thinks that you're creating a secondary file and begins keeping track of how many fields you're creating. To clear `Field: 1` off your status line press <kbd>Home</kbd>,<kbd>Home</kbd>,<kbd>↑</kbd>, then <kbd>Ctrl</kbd>+<kbd>Home</kbd> twice.

#### Q. Can I include some PostScript in my document?

Yes, use `Printer Command`, <kbd>Shift</kbd>+<kbd>F8</kbd>,<kbd>4</kbd>,<kbd>6</kbd>,<kbd>2</kbd>.

You can insert a file, or a short string.

This might be useful to include a watermark, special characters, and so on.

#### Q. Why can't I bind Ctrl-I or Ctrl-J in Keyboard Layout?

The sequence <kbd>Ctrl</kbd>+<kbd>I</kbd> is indistinguishable from <kbd>Tab</kbd> in terminal applications, so it's not possible to bind it to anything other than <kbd>Tab</kbd>.

This is also true for <kbd>Ctrl</kbd>+<kbd>J</kbd> and <kbd>Enter</kbd>.

However, there is a workaround.

If you're using XTerm, you could add something like this to your `.Xresources`

```
XTerm*vt100.translations:   #override       \n\
     ^<Key>I:               string("\014") 
```

> Note: You can use any other sequence.

The sequences <kbd>Ctrl</kbd>+<kbd>S</kbd> and <kbd>Ctrl</kbd>+<kbd>Q</kbd> are a bit different, they're reserved by the terminal driver.

If you don't usually use them, you can simply add `stty stop undef` and `stty start undef` to your `~/.profile` to make those keys available to applications.

#### Q. What does it mean if the filename is displayed in brackets?

The file is in use, so `wp` opened it read only. This means that either you or another user has the file open in a different terminal.

WordPerfect uses advisory locks, see `flock(2)`. You can use the standard utility `lslocks` to see who holds the lock.

If you don't like this feature, it can be disabled by running `touch /opt/wp80/shlib10/.WP.NO_FLOCK` as root. 

#### Q. How do I specify a filename to open on the commandline?

WordPerfect works a little differently to other UNIX applications, it assumes you want to manage all your documents in a central directory.

To choose that directory, navigate to `File > Setup > Location of Files > Documents`.

> Note: You can also choose whether you prefer file extensions or not, `File > Setup > Initial Settings > Save/Retrieve with .wp Extension`.

- If you specify a *relative* filename on the command line, WordPerfect will look for a file *relative* to your *Documents* directory.
- If you specify an *absolute* filename, WordPerfect will try to open that exact filename.

> Note: An *absolute* filename **must** begin with an `/`.

The main source of confusion is when you want to open a file in the working directory, and try `wp ./file.wp`. That is
a *relative* filename, so WordPerfect will try to open `/home/user/Documents/./file.wp`.

Instead, you should specify `$PWD/document.wp`.

You could set your *Documents* directory to `/proc/self/cwd` if you don't like this behaviour.

#### Q. I clicked in the Reveal Codes window and my document disappeared!

Don't worry, your document is safe - you found an alternate shortcut for `Switch`, so you simply switched to another document window.

You can either press <kbd>Shift</kbd>+<kbd>F3</kbd>, or click again to return to your previous document.

#### Q. Can I bind <kbd>Esc</kbd> to `Cancel`?

The <kbd>Esc</kbd> key can only be used as a *leader*, meaning it begins another command.

It is possible to bind the sequence <kbd>Esc</kbd>,<kbd>Esc</kbd> (that is, pressing <kbd>Esc</kbd> twice), which begins a `Repeat` operation by default. You can press <kbd>F3</kbd>,<kbd>Esc</kbd>,<kbd>Esc</kbd> to read the documentation for `Repeat`.

This default behavior can be confusing, because there is no timeout between the two key presses. For example, you might press <kbd>Esc</kbd>, get distracted for a moment, and then press something else like <kbd>F1</kbd>.

Because of the way terminal escape sequences work on UNIX, WordPerfect would interpret this as <kbd>Esc</kbd>,<kbd>Esc</kbd>,<kbd>O</kbd>,<kbd>P</kbd>, which means `Repeat` <kbd>O</kbd> `n` times (where `n` is the last used repeat count), then press <kbd>P</kbd>. That means you get a confusing string like `OOOOOOOOOOOOP` entered into your document, and wonder what you did.

If you cannot get used to this, you could map <kbd>Esc</kbd> to `Cancel` in your terminal, you will need to bind `Repeat` to something else if you want it.
