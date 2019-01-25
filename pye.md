# pye module
<br>

Adapted from original source: [Micropython-Editor](https://github.com/robert-hh/Micropython-Editor).

**Description**

A small text editor written in Python, allowing to edit files locally.<br>
The editor assumes a VT100 terminal. It works in Insert mode.<br
The following list shows most of the commands.

|Key(s)|Function|
|:---|:---|
|Up Down Left Right| Cursor movement by one line or char|
|PgUp & PgDd|Page up/down|
|Home End|Goto the start or end of a line. Both keys toggle between the first/last non-blank and the start/end including blanks|
|Enter|Enter a line break at the cursor position. Auto-indent is supported|
|Backspace|Delete char left to the  cursor (The key must be set to ASCII-Del)|
|Del|Delete the char under the cursor. At the end of the line join the next line. If autoindent is enabled, delete also the leading spaces of the joined line. If lines are marked, delete the marked area|
|Tab & Backtab|Insert or remove spaces up to the next tab position. If lines are marked, indent or unindent (opt)|
|Ctrl-O|Open a new file. If the file name is left empty, an empty buffer is opened|
|Ctrl-W|Toggle to the next file buffer|
|Ctrl-Q or Ctrl-\|Close a file buffer or end line-edit|
|Ctrl-S|Save to file with the option to change the file name|
|Ctrl-W|Switch to the next file buffer|
|Ctrl-F|Find|
|Ctrl-N|Repeat last find|
|Ctrl-H|Find and Replace (opt)|
|Ctrl-G|Go to a line|
|Ctrl-T|Go to the first line (opt)|
|Ctrl-B|Go to the last line (opt)|
|Ctrl-K|Goto the bracket matching the one under the cursor (opt)|
|Ctrl-L|Mark/Unmark the current line. The mark can then be extended by moving the cursor|
|Ctrl-X or Ctrl-Y|Cut the marked lines
|Ctrl-C or Ctrl-D|Copy the marked lines
|Ctrl-V|Insert the copied/cut lines|
|Ctrl-Z|Undo the last change(s)|
|Ctrl-P|Comment/Uncomment a line or marked area|
|Ctrl-A|Change settings for tab size, search case sensitivity, auto-indent, comment string and writing tabs (opt)|
|Ctrl-E|Redraw the screen. On WiPy and PyBord it shows the amount of free memory|  

More details can be found in the doc file.<br>
On reading files, tab characters are expanded to spaces with a tab size of 8, and trailing white space on a line will be discarded. Optionally, tabs can be written when saving the file, replacing spaces with tabs when possible. However, the original state of tabs will NOT be restored when the file is written.<br>
The screen size is determined, when the editor is started, when the Redraw-key (Ctrl-E) is hit or on any file window change (Ctrl-W).

**Usage:**

```python
>>> from pye import pye
>>> pye('/flash/test.txt')
```
