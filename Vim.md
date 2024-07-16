# Lovely Vim

[[/images/Vimlogo.svg.png]]

# Contents

Abbreviation:
+ <> tags refer to user input:
	- `<number>` - insert number consisting [0-9]
	- `<symbol>` - alphanumber symbol
+ [argument | argument] - or, choose one of the options enclosed in square brackets

# Multiple files

Open multiple files:
```bash
$ vim file1 file2 file3
```
Navigate with `:next` and `:previous` (or`:Next`) commands (shorthand versions include only first letter) to go to the next/previous respectively.

Previously opened file is considered the _alternate_ file. `#` register
contains the name of this file.
+ `CTRL-^` - go to alternate file
+ `<count>CTRL-^` - go to count file

# Cut, paste, and copy

Anything deleted with a command, e.g. __d__, __x__, the text is saved; can be
pasted back with __p__ command.

+ `[[yy] | [Y]]` - copy current line
+ `[[dd] | [D]]` - cut current line
+ `[[y] | [d]]` - copy or cut
	+ `[[j] | [arrow down]]` - current and line below
	+ `[[k] | [arrow up]]` - current and line above
+ `[:]<start>[,]<end>[[y] | [d]]` - copy or cut line between lines start and
end (included); you can also copy/cut till label - just create a label
somewhere, then use `[y][']<label>`
+ `[p]` - paste line under cursor
+ `P` - paste line before cursor (`[g][P]` - paste before
cursor and move to the next line)
+ `[x]` - cut character under cursor
+ `[“]<letter>[command]` - specify the buffer for the command
	+ `[\_]` - underscore, empty buffer
+ `<number>[operation]` - do operation number of times
+ `[.]` - repeat last operation in a whole
+ `[:read] <filename>` - yank and paste everything from specified file into
current buffer; can prefix command with line number (including `-1`, previous
line) to specify where to paste the content
+ While in insert mode:
	+ `[Ctrl][r]<register>` - insert text from specified register (register is any lowercase letter)
	+ `[Ctrl][r][a]` - insert text from dot register (dot register holds last modification you made in insert mode
+ `[J]` - append line below to the current (physically move it)

Use of registers - `["][any lower or upper case letter][command]` will copy to
or paste from that register

# Search and substitution

`.*[]^%/\?~$` have special meaning, and have to be escaped in the search. To go
to recent searches use `/` and Up or Down keys.

`:set hlsearch` - highlight any string that matches the search pattern.
`:nohlsearch` - clear current highlighting.

By default a search is performed upon entering the pattern, `:set incsearch`
enables the behavior, where search is performed as pattern is being types in.

+ `[*]` - go to next occurrence of the word under cursor; also highlights all
occurrences
+ `[/]<text>` - go to the first character of first occurence of text in file
starting from cursor location
	+ `[\c]` - turn on ignore case search for just one search
	+ `[n]` - go to next occurrence
	+ `[N]` - go to previous occurrence
+ `[?]<text>` - same as previous, but backwards
+ `[:][s][/]<old>[/]<new>` - substitute first occurrence of `old` by `new` (type
`[%]` before `s` for entire file)
	+ `[/]` - additional options, concatenate to command command (above); options
	below can be used separately or together
		+ `[g]` - all in current line
		+ `[c]` - confirm before doing
		+ `:s/i/o/gc` - substitute all occurrences of `i` by `o` in the current
		line and ask confirmation before doing each substitution
+ `[:]<number>[,]<number>` - apply next operation in between lines specified
+ `[:noh]` - turn off highlighting

Abbreviation

+ `:abbreviate <abbreviation> <exp>` - create an `abbreviation` which will be
expanded to `exp`; without any arguments shows the list of abbreviations

Type abbreviation, then a whitespace character space and it will be
automatically expanded. Press `Ctrl-V` and then space to avoid expansion.

---

`[CRTL-I` - jump to the word under the cursor staring at the beginning of the
current file. Search also includes files brought by #include directives.
`]CTRL-I` does the same, but starts search from the current cursor location
forward.

---

`gd` - search for the local declaration of the variable under the cursor.
`gD` - global definition of the variable under cursor.

---

`[CTRL-D`, `]CTRL-D` search for definition of the macro under the cursor, first
and next definition respectively.

---

`[d`, `]d` display the definition of the macro under the cursor, first and next
definition respectively. `[D` and `]D` show all definitions of the macro,
starting from first and next (after cursor location) respectively.

# Spell checking

+ `]s` `[s` - move to misspelled word
+ `z=` - open suggestions list
+ `zg` - add word to vim's dictionary
+ `zw` - mark word as incorrect

# Marks and folders

Highlight region in vim, then `[[:][fold] | [zf]]` - fold lines

`fo` - is short for `fold`

+ `<number>[,]<number>[fo]` - same as previous, folder in between lines specified (toggle is same)
+ `[,][+]<number>[fo]` - fold current line and lines passed relative to it (below it)
+ [mb][%][zf’b] - fold lines !dont try this, needs checking!
+ `[za]` - open/close toggle
+ `[zo]` - open folding
+ `[zc]` - close folding
+ `[zd]` - delete folding

Marks stay with the text, even if text moved (because a text about has
been moved due to text being inserted or removed. If a text containing a
mark is deleted, a mark disappears as well. `:marks` - list all marks.
+ `[m][any_lowercase_character]` - create local mark
+ `[m][any_uppercase_letter]` - create global mark
+ `['][label]` - go to the mark created before (single quote or backtick);
  Single quote moved to the beginning of the line containing the mark,
  backtick moves to the marked line and column.

Special marks:
+ `.` (dot) - last place where a change was made
+ `'` - last place where cursor was in the current file
+ `"` - last place where cursor was when the file was closed
+ `[` - the start of the last insert
+ `]` - the end of the insert
	* `['][']` - go to last jump

Deleting a long series of lines:
1. Go to beginning of text to be removed
2. Mark it, e.g. `ma`
3. Go the end of the text to be removed, and `d'a`

[docs on marks](https://vim.fandom.com/wiki/Using_marks)

# Motion

Press while in normal mode:

+ `[w]` - go to the beginning of next word
+ `[b]` - go to the beginning of previous word
+ `[e]` - go to the end of current(next) word
+ `[gg]` - go to start of file
+ `[G]` - go to end of file
+ `[Ctrl][e]` - scroll down
+ `[Ctrl][y]` -scroll up
+ `[Ctrl][d]` - jump down half screen
+ `[Ctrl][u]` - jump up half screen
+ `[Ctrl][f]` - jump down full screen
+ `[Ctrl][b]` - jump up full screen
+ `<number> [[gg] | [G]]` - go to the specified line
+ `[-]` - go the previous line (beginning)
+ `[+]` - go to the next line (beginning)
+ `[0]` - go to beginning of line
+ `[$]` - go to end of line
+ `[^]` - go to the first non blank character on the line
+ `[%]` - go to matching [], {}, or (); also matches C comments, `#ifdef` with
  `#endif`, and jumps through `#if`, `#else`, and `#endif`
+ `[f]<symbol>` - go to specified symbol in the current line; then use `[;]` or `[,]` to more the next or previous one respectively
+ `[F]<symbol>` - same as f, but backwards
+ `[t]<symbol>` - same as f, but go to one symbol before specified
+ `[T]<symbol>` - same as t, but backwards
+ `[H]` - go to the top of the screen
+ `[M]` - go to the middle of file
+ `[L]` - go to the last line
+ `[z]`
	* `[z]` - center current line
	* `[t]` - make current line the top most
	* `[b]` - same as above but bottom most
+ `[Ctrl][o]` - go to the previous jump (be careful with what is considered to be a jump in vim - hjkl      are not jumps)
+ `[Ctrl][i]` - go to the next jump
+ `[K]` - get a man page for the word under cursor. Append count to specify a
  section, e.g. `2K`. Program to be executed 

Jump history
+ `[:jumps]` - view history
+ `[Ctrl][i]` - go to next jump
+ `[Ctrl][o]` - go to previous jump

i{, i[, i", i' - all text between matching items, e.g. yank/delete/shift text.

# Back to the future

+ `[u]` - undo last command
+ `[U]` - return current line to its original form
+ `[Ctrl][r]` - undo undos

# Editing

+ `[r] <letter>` - replace letter under cursor
+ `[R]` - enter replace mode, every typed character deletes existing one
+ `[v]` - enter visual mode
+ `[Shift][v]` - enter visual line mode
+ `[Ctrl][v]` - enter visual block mode
+ `[C]` - erase from cursor till end of line and enter insert mode
+ `[cc]` - erase current line and enter insert mode
+ `[ce]` - delete current word and go to insert mode
+ `[d]` - delete operator
	* `[w]` - until next word, excluding first character
	* `[e]` - until next word, including first character
	* `[i]` - inside; for example `di“` - delete everything inside quotes; works the same with `[c]`
		- `[p]` - paragraph
		- `[t]` - tags
		- `["]` - quotes
+ `~` - change case and move to the next character.
+ `J` - join lines, separate by space; `gJ` - without adding a space between
  lines

Digrpahs are used to type special characters that are not present on the
keyboard. `:digraphs` to show all available characters and how to type them.
To type in a special character enter `Ctrl-K<sequence>`, e.g. `Ctrl-Kc0`.

# Macros

+ `[q]<letter>[command sequence][q]` - record macros
	* `[@]<letter>` - apply to the current cursor location
	* `[@@]` - rerun last macros
+ `[[Ctrl][N] | [Ctrl][P]]` - autocomplete
+ `[Ctrl][X] [Ctrl][N]` - autocomplete only in current file
+ `[Ctrl][X] [Ctrl][F]` - autocomplete for filenames

# File, buffer

_Buffer_ describes a file being edited. It is actually a copy of the file;
when one finishes changing the buffer and exits, the contents of the buffer
are written to the file. Buffers also contain marks, settings and other stuff.

A buffer has 3 states:
+ active - appears onscreen
+ hidden - a file is being edited, but doesn't appear onscreen
+ inactive - the file isn't being edited, but keep in the information
  about it anyway (just the name)

Get the list of all current buffers with `:ls` or `:buffers`. First column
is the buffer number, second - flags indicating buffer state, third is the
name of the associated file.
+ `-` - inactive
+ `h` - hidden
+ `%` - current
+ `#` - alternate
+ `+` - file has been modified

+ `[:bd] <file_name>` - delete buffer
+ `[:buffer] <n>` - jump to nth buffer
+ `[:b]` - go to the next buffer
	* `<substring>` - unique filename substring will make it jump to that buffer
+ `[ZZ]` - save current file and exit (HACK!)
+ `:sbuffer <n>` - split the window and start editing the buffer

Append s - to do split first
+ :blast - last buffer
+ :brewind -first buffer
+ `<count>[:bnext]` - go to next buffer also bn
+ `<count>[:bprevious]` - go to previous buffer also bp

Usually when the last windows of a file is closed, the associated buffer
becomes inactive.
:set hidden - keep the contents of all old buffers around while editing.
:hide - hides the buffer (:hidden option does not affects the behavior)


+ `[:w]` - save file
+ `[:q!]` - quit without saving changes
+ `[:w] <file_name>` - save current buffer as file_name
+ `[:e] <file_name>` - edit specified buffer (can not switch to those with `:n` and `:N`),
  same as `[:vi] <file_name>`
+ `[:b] <file_name>` - opens specified buffer, auto-completion works as well
(can use buffer number instead of file name as well)
+ `[Ctrl][w] [arrows | [hjkl] | w]` - move to another buffer
+ `[Ctrl][w] [Shift] [hjkl]` - move current buffer elsewhere
+ `[Ctrl][w] <number>  [+ | -]` - increase/decrease the size of the current buffer
+ `[Ctrl][w]=` - make all windows the same size (or as close as possible)
+ `<count>[Ctrl][w]_` - make current windows count lines high; without count
  maximizes the size
+ `[:tabe] <file>` - open file in another tab (to open multiple files in tabs add -p flag)
	* `[gt]` - go to the next tab
	* `[gT]` - go to previous tab
	* `<i>[gt]` - go to ith tab
+ `[:tabm] <number>` - move current tab elsewhere
+ `[:tabs]` - list all files in tabs
+ `[:tabo]` - close all tabs except current
+ `[:tabc]` - close current tab
	* `<i>` - close ith tab
+ `[qa]` - close all buffers/tabs
+ `[:mks] <session_name>` - save a session with tabs for next login
	* vim -S session_name - open session
	* vim -p file1 file2 file3 - open 3 files at ones in tabs
+ `[:mks!] <session_name>` - save changes to session (if you added/deleted tabs)
+ `:split`, `:sp` - splits the screen into 2 (horizontally), by default shows the
  same file. Pass name of the file to open another file.
+ `[:vs]` - open new buffer vertically
+ `[:sp]` - open new buffer horizontally
+ `:<number>split <file>` - number of lines in the new file (window size)
+ `:<count>split +<command> <file>` - general form (initial Vim command, e.g.
  `/pattern`.

+ `:new` - same as split, but opens a new file

# Visual mode

There are 3 visual modes:
+ character-by-character - v
+ linewise - V
+ block - CTRL-V

Exit visual mode with <Esc> or CTRL-\CTRL-N or by pressing the mode that is
currently used, e.g. v in char-by-char visual mode.

C, R, and S do the same thing in visual mode - delete the text on the current
line and start insert mode.

`>`, and `<` indent selected lines by one "shift width" (controlled
by _shiftwidth_ settings). `=` indents the text.

K command (just like normal K) looks up highlighted text with man command.

To get help on commands that operate in visual mode use `v_` prefix, e.g.
`help v_d`; on commands in visual block mode use `v_b_`.

# Insert mode enter

Press while in normal mode:

+ `[i]` - under cursor
+ `[I]` - at the beginning of line
+ `[a]` - after cursor
+ `[A]` - at the end of line
+ `[o]` - new line under cursor
+ `[O]` - new line above cursor
+ `[s]` - delete character and insert
+ `[S]` - delete line and insert

Open file at particular line (plus actually executes any vim command):
```shell
$ vim file +<i>
```

# Fun stuff:

+ `[[Operation]<count>[motion]]` - for example, [d2w] - deletes next two words
+ `[!][shell_command]` - run shell command within vim, can be prepended with
  motion, e.g. sort a list of file in separate line with `!'a sort` (a mark was
  created beforehand)
+ `[!!][shell_command]` - run shell command and paste output under cursor
+ `[:make]` - trigger make within your vim!
+ `[Ctrl][R][=][expression]` - calculator in vim!!! Use it in insert mode - result will be printed in file
+ anything preceded with `+` in command line will be interpeted as a vim command; example
removing first two lines in a file:
https://hello.com
	```shell
	$ vim +1,2d +wq file.txt
	```
+ `vim -d file1 file2` - open two files with vim in diff mode; `do` - diff
obtain, `dp` - diff put; from within vim `[:diffsplit] <filename>` or
`[:vert] [diffsplit] <filename>`; `[:set] [diffopt]` - check diff options;
`[:set] dip+=vertical` - make vertical split the default
+ `[g][f]` - open file while on the filename in vim; can even do on URLs! (if
you have wget or curl installed)
+ `[g][Shift][f]` - open file on the specified column and row (if it is in the
following format - `hello.txt:10:22`, fe, complier error)
+ `[r] [!][ls]` - insert output of command into current buffer (doesn't work)
+ `[%][!] [jq][.]` - run `jq` on current file (THIS IS CRAZY)
+ `:grep` - runs external grep command; `:grep -w var *.c` - looks for _var_
  variable in all C files (`-w` tells grep to look for full words only). Use
  `:cnext`, `:cprevious`, and `:cc` command to go through the list of matches.

## Configuration

+ `[:set]` - view all current settings
+ `[:help] option-summary` - all available options
+ `[:set] [clipboard=unnamedplus]` - connect system and vim clipboards

### Syntax highlighting

Turn on with `:syntax on`.

Every color scheme has 2 sets of syntax colors: one for light background,
another for dark background. Vim tries to guess which one the termal has at
the moment, and sets _background_ option accordingly. `:set background?`
to see the current value; `:set background=light` or dark to change the
setting.

File extensions are used to determine the file type. For non-standard
extensions file type must be set explicitly, e.g. `:set filetype=c`.
To make this setting automatic see `:help new-filetype`.

To run a color test use one of the following:
+ `:edit $VIMRUNTIME/syntax/colortest.vim
+ `:source %`

### Indentation

`>>`, and `<<` shift a single line one shift width. Set shift width with
`:set shiftwidth=4`. To shift multiple lines either prepend command with
a count, e.g. `5<<`, or append a motion command, e.g. `<3j`. CTRL-D in insert
mode backs the line one shift width back.

`=<motion>` commands indents selected text using Vim's internal
formatting program. Useful for indenting a block of text, e.g. while on opening
bracket `=%` command for the following code correctly indents the whole block:
```c
{
if (strcmp (arg, option1) == 0)
return (1);
if (strcmp (arg, option2) == 0)
return (1);
return (0);
}
```

---

_cindent_ works for C-style programs (C, C++, Java, etc). File is automatically
indented according to "standard" C style. Turn on with `:set cindent`; for
automatic detection add in .vimrc:
```vim
filetype on
autocmd FileType c,cpp set cindent
```

---

_smartindent_ indents each line the same amount as the preceding one, adding
or removing an extra level if the line contains `{` or `}`. An extra
indedent is also added for any keywords specified by `cinwords` option.

If a line starts with `#`, all indentation is removed (for all preprocessor
directives to start from column 1). Indentation on the next line is
restored.

---

_autoindent_ indents new lines same as previous line.

## Debugging

Steps to get started

1. `:packadd termdebug` - load the plugin
2. `:Termdebug` - start debugging
3. `(gdb) file a.out` - load the program (alternatively pass a.out to the command above)

`(gdb) quit` - quit debugger

### Simple commands

+ `(gdb) next`, `:Over` - execute current line and stop at the next line
+ `(gdb) step`, `:Step` - execute current line and stop at the next statement, entering functions
+ `(gdb) finish`, `:Finish` - execute until leaving the current function
+ `(gdb) where`, `:Break` - show the stack
+ `(gdb) frame <N>` - go to Nth stack frame
+ `(gdb) continue`, `:Continue` - continue execution
+ `CTRL-C`, `:Stop` - interrupt the program
+ `(gdb) print`, `:Evaluate` `:Ev` - evaluate expression under cursor

### Other commands

+ `:Gdb` - jump to gdb window
+ `:Program` - jump to program window
+ `:Source` - jump to source code window or create one
+ `:Break` - set a breakpoint at the current line
+ `:Clear` - delete a breakpoint at the current line

Create your own shortcuts that will work in any window using `TermDebugSendCommand()` function, which takes gdb command as argument:
```vim
map ,w :call TermDebugSendCommand('where')<CR>
```

[gdb reference](https://ftp.gnu.org/old-gnu/Manuals/gdb/html_chapter/gdb_3.html)

## Miscellaneous 

`:set list` - turn on list mode, tabs are shown as `^I`, end of line is marked
with `$`.

`expandtab` inserts spaces instead of tab. Use `CTRL-V<Tab>` in insert mode to
force put a Tab character - `CTRL-V` tells Vim not to mess with the following
character.

## Interesting links

+ https://medium.freecodecamp.org/learn-linux-vim-basic-features-19134461ab85
+ http://vim.wikia.com/wiki/Mapping_keys_in_Vim\_-\_Tutorial\_(Part_2)
+ http://learnvimscriptthehardway.stevelosh.com/chapters/07.html
+ https://hashrocket.com/blog/posts/8-great-vim-mappings
+ https://www.shortcutfoo.com/blog/top-50-vim-configuration-options/
+ https://dougblack.io/words/a-good-vimrc.html
+ https://stackoverflow.com/questions/736701/class-function-names-highlighting-in-vim
+ https://stackoverflow.com/questions/29192124/how-to-color-function-call-in-vim-syntax-highlighting
+ https://stackoverflow.com/questions/736701/class-function-names-highlighting-in-vim
+ https://stackoverflow.com/questions/37777417/how-to-use-vim-key-bindings-with-visual-studio-code-vim-extension - exit key mapping in vscode for vim extension:
+ http://vimdoc.sourceforge.net/htmldoc/options.html#'statusline', http://vimdoc.sourceforge.net/htmldoc/windows.html#status-line - status line

## Links

+ [wiki page](http://en.wikibooks.org/wiki/Vi)
+ ftp://ftp.vim.org/pub/vim/doc/book/vimbook-OPL.pdf. (vim book)
+ [wiki article on vi creator](http://en.wikipedia.org/wiki/Bill_Joy)
+ [wiki article in vim author](http://en.wikipedia.org/wiki/Bram_Moolenaar)
+ [vim adventures](https://vim-adventures.com/)
+ [vim ninjas!](https://www.vimgolf.com/)
+ [Vim Cookbook](http://www.oualline.com/vim-cook.html)
