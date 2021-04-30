# Configuration

yui will look for a configuration file at one of the following places, in the following order:

1. `$HOME/.yuirc`
2. `$XDG_CONFIG_HOME/yui/yuirc`
3. `$HOME/.config/yui/yuirc`

Note that none of these are created automatically, you will have to manually create them. A default `yuirc` is provided in the `examples` folder.

Similarly to `.bashrc`, the `.yuirc` file is just a yui script. You can set individual options like this:

```sh
set hist_ign_space=false
```

Extensive configuration can be done in a special section of the file denoted by `set STARTBLOCK` and `set ENDBLOCK`:

```sh
set STARTBLOCK

completion_type=list
bracketed_paste=true

# Spaces between the values are not supported
# hist_ign_space = true <-- will not work

# Option values are case insensitive, the following are all equivalent:
hinting_color=BrightBlack
hinting_color=Brightblack
hinting_color=brightblack
# However, this one is not
# Hinting_Color=brightblack <-- invalid key

set ENDBLOCK
```

At runtime, configuration can be specified using the `set` builtin. Changes will take effect immediately:

```sh
$ set edit_mode=vi
$ set keyseq_timeout=0 completion_limit=100
```

Changes made at runtime using `set` affect the current session only. If you open a new session, the options will be read from your config, or fallback to the defaults.

## Options

Here is a list of all the currently available options:

`hist_ign_space=(true|false)`

  - Don't add command to history if command is prefixed with a space. Default: true

`hist_ign_dups=(true|false)`

  - Don't add duplicate commands to history. Default: false

`hist_max_size=(integer)`

  - Maximum size for the history file. Default: 1000

`completion_type=(list|circular)`

  - Whether to use bash-like list completions, or zsh-like circular completions. Default: list

`completion_limit=(integer)`

  - The number of possible completions before prompting the user whether they should be displayed. Only has effect when `completion_type=list`. Default: 50

`hinting_color=(color)`

  - The color for the hint text. Default: BrightBlack. Can be one of the following values, corresponding to your terminal colors: Black, Red, Green, Yellow, Blue, Magenta, Cyan, White, BrightBlack, BrightRed, BrightGreen, BrightYellow,  BrightBlue, BrightMagenta, BrightCyan, BrightWhite

`keyseq_timeout=(integer)`

  - The timeout for ambiguous key sequences. Default: 10

`edit_mode=(vi|emacs)`

  - Which readline editing mode to use. Default: emacs

`auto_add_history=(true|false)`

  - Whether or not lines are automatically added to history. Default: false

`bell_style=(audible|none|visible)`

  - The type of terminal bell style to use. Default: none

`color_mode=(enabled|forced|disabled)`

  - Whether colors should be enabled or not. Default: enabled. Can be one of:
   - `enabled`: display colors if terminal is supported
   - `forced`: display colors even if terminal is not supported
   - `disabled`: don't display colors, even if terminal is supported

`tab_stop=(integer)`

  - Number of horizontal characters taken up by a tab. Default: 8

`check_cur_pos=(true|false)`

  - Check if cursor is at the leftmost position before displaying prompt to avoid overwriting output without a newline. You probably want to set this to true if you want to see output of commands that don't print a newline at the end (eg: `printf`). Default: false

`bracketed_paste=(true|false)`

  - Whether or not to use readline's bracketed paste, which will insert pasted text as a single unit rather than character by character. Can prevent accidental execution of escape sequences and edit keybindings. Default: true

## Aliases

Aliases can be specified in bulk similarly to settings with the `alias STARTBLOCK` and `alias ENDBLOCK`.

```sh
alias STARTBLOCK

ls='ls -color=auto'
ll='ls -al'
grep='grep --color=auto'

alias ENDBLOCK
```
