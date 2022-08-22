This is a list of known bugs in WordPerfect for UNIX.

##### Kerning

If you enable *kerning* with <kbd>Shift</kbd>+<kbd>F8</kbd>,<kbd>4</kbd>,<kbd>6</kbd>,<kbd>1</kbd>, the kerning is correctly applied to printed documents, but does not appear to be used when calculating hyphenation zones or soft breaks.

##### {KTON}

The macro command `{KTON}` may crash if given an empty string. This can be a problem if you're passing something like `{SYSTEM}Left~`, because that can return an empty string if there is no character to the left.

A workaround is to always specify a backup character, for example `{KTON}{SYSTEM}Left~x~`, this will return the code for `x` if `{SYSTEM}Left~` fails.