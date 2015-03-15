
---
### Module menu

The main tools are in the module menu. It is opened in almost any UI context in
Far Manager by `[F11] \ PowerShellFar`. Some of the menu commands are briefly
described below with pictures.

![](https://raw.githubusercontent.com/wiki/nightroman/FarNet/images/psf-menu.png)

---
### Command console

Well, this is the PowerShell console. This is the genuine console where console
applications work fine even with interaction, unlike in GUI PowerShell hosts.
But this is not the *ConsoleHost*, this is the *FarHost* console with many
advantages.

First of all, the command line is an editor with usual actions, i.e. text
selection, copy, cut, and paste work as expected, not like in the Windows
console. And there are more features, see further.

---

On typing the current command can be auto-completed from a pop-up menu with
matching entries from the history. Note that history is persistent between
sessions.

![](https://raw.githubusercontent.com/wiki/nightroman/FarNet/images/psf-cc-auto.png)

---

`[Tab]` is for *TabExpansion*, as usual. But code completion is implemented as
a pop-up menu with an incremental filter on typing. This is much more useful
than *ConsoleHost* completion.

![](https://raw.githubusercontent.com/wiki/nightroman/FarNet/images/psf-cc-tab.png)

---

`[F7]` shows the full command history list. The history is persistent between
sessions, by default it keeps the last 1000 entries. Typing in the list works
as an incremental filter.

![](https://raw.githubusercontent.com/wiki/nightroman/FarNet/images/psf-cc-history.png)

---

`[F1]` in the command line shows in the viewer context dependent help for the
current command or its parameter.

![](https://raw.githubusercontent.com/wiki/nightroman/FarNet/images/psf-cc-help.png)

---

`[F4]` opens the editor where a multiline command can be composed or a code
snippet pasted. The saved command is invoked on exiting. Note that syntax
highlighting works in editors.

![](https://raw.githubusercontent.com/wiki/nightroman/FarNet/images/psf-cc-F4.png)

---
### Invoke commands

Unlike *Command console* with its command line opened from panels, this command
input box can be opened from almost any UI context. Note that `[Tab]` also
works for *TabExpansion*.

![](https://raw.githubusercontent.com/wiki/nightroman/FarNet/images/psf-ic-tab.png)

---

Ability to invoke commands from any context is useful for exploring the current
UI objects, e.g. `$Far.Editor` invoked from the editor shows the editor object
properties. Note that output is shown in the viewer, not written to the
console.

![](https://raw.githubusercontent.com/wiki/nightroman/FarNet/images/psf-ic-far-editor.png)

---
### Editor console

There are three types of editor consoles for main, local, and remote sessions.
The editor console emulates the console window. The last line is the command
line. Output is appended to the same editor.

Points of interest:

- Syntax highlighting of commands and even command output.
- Local and remote consoles are asynchronous and do not block the UI.
- Unlike *Command console*, *Editor console* can be opened from any UI.

![](https://raw.githubusercontent.com/wiki/nightroman/FarNet/images/psf-editor-console.png)

---
### Power panel

The *Power panel* menu prompts to choose and open a panel for a PowerShell
provider drive in order to explore items and perform standard operations like
copy (`[F5]`), move (`[F6]`), rename (`[ShiftF6]`), remove (`[F8]`, `[Del]`).
Copy and move require two panels opened. View (`[F3]`) and edit (`[F4]`) also
work if a provider supports item content.

![](https://raw.githubusercontent.com/wiki/nightroman/FarNet/images/psf-power-panel.png)

---
### Debugger

PowerShell breakpoints are set interactively by `[F11] \ PowerShellFar \ Debugger`.
Note that line breakpoints are highlighted in the script editor.

![](https://raw.githubusercontent.com/wiki/nightroman/FarNet/images/psf-debugger-menu.png)

---

When a breakpoint is hit the debugger dialog is opened. It shows the source
code and provides options for stepping through the code and other commands
including opening a command or editor console.

![](https://raw.githubusercontent.com/wiki/nightroman/FarNet/images/psf-debugger-dialog.png)

---
### Errors

This is the list of PowerShell errors, the content of `$Error`. If an error has
the source information (there is a tick on the left) then `[F4]` opens the
source at the error line. `[Del]` removes all errors.

![](https://raw.githubusercontent.com/wiki/nightroman/FarNet/images/psf-errors.png)

