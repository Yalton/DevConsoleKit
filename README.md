# DevConsoleKit (Godot C# addon)

A small, dependency-free in-game developer console for Godot 4 / C#: a command
dispatcher, a base class for command handlers, a set of built-in core commands
(`help`, `clear`, `exit`, `echo`, `list`), and a console UI with scrollback and
command history.

This is the **portable core** only. Game-specific commands (spawning, cheats,
wave control, etc.) live in your own project as additional handlers — see
"Adding your own commands" below.

Everything is under the `DevConsoleKit` namespace and has **no dependency** on
any project-specific logger or singleton (it logs via Godot's `GD.Print` and
defers command execution with `CallDeferred`).

## Files

| File | Role |
|------|------|
| `DevConsoleManager.cs` | Autoload singleton (script-first, no `.tscn`). Command registry + dispatcher; spawns its own `CoreCommands` child in `_Ready()`. |
| `BaseCommandHandler.cs` | Base `Node` for command handlers. Registration + arg-parse helpers. |
| `CoreCommandHandler.cs` | Built-in commands: help / clear / exit / echo / list. |
| `DevConsoleUI.cs` | `Control` for the console window (input, output, history). |
| `Log.cs` | Internal `GD.Print` logging shim. |
| `DevConsole.tscn` | Ready-to-use console UI (theme-free, drop into a CanvasLayer). |

> `DevConsole.tscn` (the UI scene) references scripts at
> `res://addons/DevConsoleKit/...`, so the folder must live at exactly that
> path in the consuming project (the install command puts it there).
> `DevConsoleManager` itself has no such requirement — it's a plain script
> autoload and carries no hardcoded install path.

## Install

```bash
git submodule add -b stitchability git@repo.billbert.co:yalt/DevConsoleKit.git addons/DevConsoleKit
```

## Wiring

Register the autoload in `project.godot`:

```ini
[autoload]
DevConsoleManager="*res://addons/DevConsoleKit/DevConsoleManager.cs"
```

Then use it:

```csharp
using Godot;
using DevConsoleKit;

public partial class Main : Node
{
    public override void _Ready()
    {
        // autoload prints "[DevConsoleKit] live" when it starts
        GD.Print(DevConsoleManager.Instance.HasCommand("help"));   // true
    }
}
```

Running the game prints `[DevConsoleKit] live` once.

Instance `res://addons/DevConsoleKit/DevConsole.tscn` under a `CanvasLayer` in
your main scene so the console UI draws on top. The toggle input action
`toggle_dev_console` defaults to the backtick key; the manager registers it when
your project does not define it. To use another key, define an action named
`toggle_dev_console` in `project.godot` (Project Settings → Input Map); yours
wins. `DevConsoleManager` creates its own
`CoreCommandHandler` child in code; there is nothing else to instance.
In the editor (or an export with the `enable_console_dev` feature tag), press the
toggle key and type `help`.

## Enabling / security

`DevConsoleManager.EnableConsoleAccess` defaults to **false** and self-enables
only when:
- running from the Godot editor (`OS.HasFeature("editor")`), or
- the export preset declares the custom feature tag `enable_console_dev`.

This gate governs command **execution** (`ProcessCommand` refuses to dispatch
while disabled, as defense-in-depth) and the UI's toggle input — it does not
gate command *registration*: `CoreCommandHandler` (and any handler you add)
registers into the manager's dictionary unconditionally in `_Ready()`, so
`GetCommands()` / `HasCommand()` reflect the full registry regardless of this
flag. The manager singleton itself always constructs — only execution and the
toggle key are gated. So production builds ship with the console inert unless
you opt in, while still letting other systems introspect the command registry
if they need to.

## Adding your own commands

Subclass `BaseCommandHandler` and override `RegisterCommands()`:

```csharp
using Godot;
using DevConsoleKit;

public partial class MyGameCommands : BaseCommandHandler
{
    public override void _Ready()
    {
        _handlerName = "MyGameCommands";
        _commandCategory = "Game";
        base._Ready();
    }

    protected override void RegisterCommands()
    {
        RegisterCommand("god", CmdGod, "Toggle invincibility", adminOnly: true);
    }

    private void CmdGod(string[] args)
    {
        // ... your game logic ...
        OutputSystem("God mode toggled.");
    }
}
```

Attach it with this line, from your main scene's `_Ready()`:

```csharp
DevConsoleManager.Instance.CallDeferred(Node.MethodName.AddChild, new MyGameCommands());
```

The handler must be a child of the `DevConsoleManager` autoload (the base class
does `GetParent<DevConsoleManager>()`). Do not declare handlers in a `.tscn` or
parent them anywhere else.

The base class gives you `Output/OutputSystem/OutputError/OutputWarning`,
`TryParseInt/Float/Bool`, `ValidateArgCount`, and `FormatTable`. Commands run
deferred (end of frame), so touching the scene tree from a handler is safe.

## Porting caveats

`DevConsole.tscn` hardcodes `res://addons/DevConsoleKit/` script paths, so the
UI scene requires that exact install path. The console is gated on the editor
or the `enable_console_dev` feature tag. Ships theme-free.

## Notes / differences from a typical in-game version

- The UI script intentionally omits `[GlobalClass]`/`[Icon]` so it never
  collides with a host project's own `DevConsoleUI`. Attach it by path.
- Show/hide is a plain `Visible` toggle. Add your own open/close animation in
  `ShowConsole()` / `HideConsole()` if desired.
