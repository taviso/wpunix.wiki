This page is a quick start guide for using WordPerfect for UNIX.

# Basics

The first thing you need to know is the menu is opened with <kbd>Esc</kbd>+<kbd>=</kbd>.

This highlights the menu bar, and you can select the option you want with <kbd>←</kbd> and <kbd>→</kbd>. Alternatively, you can press the highlighted letter of the menu you want.

The function keys always have the same meaning throughout WordPerfect. The most important ones are *<kbd>F7</kbd> Exit* and *<kbd>F1</kbd> Cancel*. Exit will close the screen and save your changes, Cancel will abandon your changes.

There is a full list of [[Keybindings]], but you don't have to learn them all now!

> Tip: You can use <kbd>Alt</kbd>+<kbd>=</kbd> and <kbd>Esc</kbd>+<kbd>=</kbd> interchangeably.

![menu](https://user-images.githubusercontent.com/123814/184524062-9245f81e-9e3e-4b70-92b8-f18333d024be.png)

# Getting Help

You can press the <kbd>F3</kbd> key at any time to open the online help. This works in most places, and will generally give you context relevant information.

> Tip: Pressing <kbd>F3</kbd><kbd>F3</kbd><kbd>F3</kbd> will bring you to the about screen!

# Configuration

Before writing your first document, you should configure where WordPerfect will save your files.

Press <kbd>Esc</kbd>+<kbd>=</kbd>, then navigate to `File > Setup > Location of Files`.

Press <kbd>7</kbd>, and choose where you would like your documents saved.

A good choice might be your home directory, or your `Documents` directory.

If you plan to create macros or rebind keys, you will also want to set your macro directory.

![setup](https://user-images.githubusercontent.com/123814/184523110-8b4854d2-d965-4c57-921e-336d98022303.png)

## Keyboard Layout

You can bind keys in WordPerfect to almost any function, or even macros.

If you've never used WordPerfect before, you might prefer to start with the `cua` layout. The `cua` layout uses some [[shortcuts|Keybindings#cua]] you might already be used to, such as <kbd>Ctrl</kbd>+<kbd>C</kbd> for *Copy*, <kbd>Ctrl</kbd>+<kbd>V</kbd> for *Paste* and <kbd>Ctrl</kbd>+<kbd>A</kbd> for *Select All*.

To do this, navigate to `File > Setup > Keyboard Layout` and select `cua`.

> Tip: CUA stands for *Common User Access*, an IBM [standard](https://en.wikipedia.org/wiki/Common_User_Access) that defined many of the keyboard shortcuts we use today!

If you don't see `cua` listed, it's possible you changed your *Keyboard/Macro Files* location. You can copy `/opt/wp80/wpmacros/cua.wpk` to your macros directory, then try again.

## Printing

The easiest way to print documents is to use the included GhostScript driver.

To enable this, press <kbd>Esc</kbd>+<kbd>=</kbd>, then navigate to `Print > Select Printer`.

Press <kbd>2</kbd> to add a printer, and select `GhostScript` from the list.

> Tip: Press <kbd>N</kbd> to search through long lists in WordPerfect!

Select this driver, then configure a destination. A good choice might be `~/printjob.ps`.

You can now print your documents with <kbd>Shift</kbd>+<kbd>F7</kbd>.

![printjob](https://user-images.githubusercontent.com/123814/184524039-60ca3020-1d1c-44ec-92a7-5a74a516a0ec.png)

> Tip: There is a useful `ps2pdf` utility included with GhostScript.

### Cups

If you would prefer to use your printer directly, remember to install the `cups-bsd` package to get `lpr`.

WordPerfect also requires the `/etc/printcap` file, which may not be populated automatically on modern Linux distributions.

There are instructions for resolving this in the [Administrators Handbook](https://debian-handbook.info/browse/squeeze/sect.config-printing.html).

# Moving Around

You can navigate around your document using <kbd>←</kbd>,<kbd>→</kbd>,<kbd>↑</kbd>,<kbd>↓</kbd>.

Pressing <kbd>Home</kbd> followed by any direction moves to the edge of the screen in that direction. Pressing <kbd>Home</kbd><kbd>Home</kbd> followed by any direction moves to the edge of the document in that direction.

You can jump to any page by pressing <kbd>Ctrl</kbd>+<kbd>Home</kbd> and entering a page number. If you enter a *letter* or punctuation, you will jump ahead to the next occurrence. For example, <kbd>Ctrl</kbd>+<kbd>Home</kbd><kbd>.</kbd> will jump to the end of the sentence.

> Tip: You can undo your last `GoTo` operation, just press <kbd>Ctrl</kbd>+<kbd>Home</kbd> twice.

## Searching

You can search your document with <kbd>F2</kbd>, you will be prompted to enter a string to search for.

> Tip: Don't press <kbd>Enter</kbd> to search, that will search for a *hard return*! Press <kbd>F2</kbd> again to start the search.

To search backwards from the cursor, use <kbd>Shift</kbd>+<kbd>F2</kbd>, and to use *Search and Replace*, use <kbd>Alt</kbd>+<kbd>F2</kbd>.

If your search contains only lowercase letters, it will be case insensitive. If you use any capitalization, it will be case sensitive.

### Search Tips

- There is a wildcard operator, press <kbd>Ctrl</kbd>+<kbd>V</kbd>,<kbd>Ctrl</kbd>+<kbd>X</kbd> and a **^X** character will be entered.
  The **^X** can represent any single character. For example, *d*^X*sh* will match *dish* and *dash*, but not *demolish*.
- Just press <kbd>F2</kbd><kbd>F2</kbd> to repeat the last search.

## Blocks

You can select passages of text with blocks, then move, copy, format or erase them. To start a block, use <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F4</kbd>, or select it from the *Edit* menu.

# Documents

You can have multiple documents open simultaneously, switch between them with <kbd>Shift</kbd>+<kbd>F3</kbd>.

> Tip: You can have per-document display settings, press <kbd>Shift</kbd>+<kbd>F3</kbd> while in the `File > Setup > Display > Colors/Fonts/Attributes` screen to choose how the second document looks!

# Formatting

WordPerfect uses invisible codes to format your document, similar to HTML tags. You can use the reveal codes feature to browse and edit the codes, <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F3</kbd>.

# Spelling and Grammar

WordPerfect has built-in spelling and grammar checking. You can access them from the `Tools` menu, and choose to check the whole document or individual words or paragraphs.

There is also a built-in thesaurus that allows you browse replacement words by repeatedly choosing from different candidates.

![thesaurus](https://user-images.githubusercontent.com/123814/188775253-78742e7d-269f-4916-b493-411c5c208b33.gif)


# Files

Use `File > Retrieve` to load a document into WordPerfect. You can press <kbd>F5</kbd> at the prompt to open a directory browser that allows you to navigate, open and  search your documents.

> Tip: You can include data from [Lotus 1-2-3](https://github.com/taviso/123elf#lotus-1-2-3-for-linux) worksheets in your documents. See [[Linking and Embedding]] for more information!

# Macros and Keyboard Bindings

You can customize how WordPerfect works by creating macros.

## Recording a Macro

`FIXME`

## Editing a Macro

You might only ever use simple keystroke macros, but WordPerfect macros can be extended with logic, flow control, variables and more.

This is beyond the scope of this introduction, but see the Further Reading section for links to more information.

## Quick Macros

You can bind macros to the keys <kbd>Alt</kbd>-<kbd>A</kbd> to <kbd>Alt</kbd>-<kbd>Z</kbd>. These are called the *Quick Macros*, they're for quick access to your most commonly used functions.

In order to make a macro a Quick Macro, when prompted for a name simply call it `alta`, `altb`, `altc` and so on. 

## Rebinding Keys

You can rebind keys to different functions, or even assign macros to any key by editing your *Keyboard Layout*.

To do this, select `Setup > Keyboard Layout` and then choose Create, Copy or Edit a layout.

This menu allows you to assign macros or functions to any key.

> Tip: Be Careful! You could accidentally assign a macro to an important key like <kbd>A</kbd> and have trouble fixing it! Always backup your keyboard file before editing it, it's stored in your Macro directory.

# Further Reading

The full manual is available online [here](https://lock.cmpxchg8b.com/files/wp8gui.pdf).

There are many excellent books on using WordPerfect, I recommend *Mastering WordPerfect 5.1 for DOS* by Alan Simpson, ISBN 0895886707. The content is almost entirely relevant to UNIX.

There is a huge number of resources on [wpdos.org](http://wpdos.org/), including many [UNIX specific hints and instructions](http://www.columbia.edu/~em36/wpdos/unix.html). In particular, there are additional guides and notes for WSL users.




