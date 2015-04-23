## Key bindings while completing file names

Use <kbd>C-m</kbd> (`ivy-done`) to exit the completion with the currently selected item.

Use <kbd>C-j</kbd> (`ivy-alt-done`) to do the same as <kbd>C-m</kbd>, except the following cases:

1. When the current item is a directory, enter that directory and continue the completion.
2. When the current item is `./`, finish the completion with the current directory.
3. When the prefix argument has been given, i.e <kbd>C-u C-j</kbd>, exit the completion with the current input
completely ignoring the candidates. This is useful for creating new files and directories.

Use <kbd>//</kbd> to switch to the root directory.  If you type out your directory precisely, typing <kbd>/</kbd> will enter it.

Use <kbd>~</kbd> to switch to the home directory.

Use <kbd>M-q</kbd> (`ivy-toggle-regexp-quote`) to toggle between your input being a regexp and not.
This is especially useful for file names, that tend to include `.`, which matches any character in
regexp mode. The matching always starts out in regexp mode, so you don't have to worry about
toggling it back.
