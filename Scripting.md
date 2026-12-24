# Scripting

There are four ways to make things happen in Gamut, and you can mix them in one project.

1. Behaviours. Twenty-two ready-made components (movement, health, hazards, collectibles, spawners,
   patrols, checkpoints, game rules and more). Make it a... in the Inspector sets up common roles in
   one click. No code at all.
2. Visual scripting. Node graphs that compile to Luau, with breakpoints and live pin values.
3. Luau. Sandboxed scripts with hot reload, a versioned API and a debugger that works from VS Code.
4. C++ and native plugins, loaded through a versioned C ABI.

Behaviours send events such as `collected`, `died` and `game_won`, so a script can react to a
no-code level without replacing it:

```lua
local Spinner = {}
Spinner.speed = 90 -- degrees per second, editable per entity in the Inspector

function Spinner:update(dt)
    self.entity:rotate(vector.create(0, 1, 0), self.speed * dt)
end

function Spinner:on_event(name, payload, sender)
    if name == "collected" then
        log.info("Got one!")
    end
end

return Spinner
```

## Reference

- [Luau script reference](https://github.com/FAHTHIZ/gamut/blob/main/docs/SCRIPT_REFERENCE.md): every function, with arguments. A lint
  check keeps it in sync with the engine.
- [Script API versioning](https://github.com/FAHTHIZ/gamut/blob/main/docs/SCRIPT_API.md): why your scripts keep working after an update.
- [VS Code debugger](https://github.com/FAHTHIZ/gamut/blob/main/tools/vscode-gamut/README.md): breakpoints, call stacks and locals.
- [Native plugins](https://github.com/FAHTHIZ/gamut/blob/main/docs/PLUGINS.md): when Luau is not fast enough or you need a C library.
- [Gameplay AI](https://github.com/FAHTHIZ/gamut/blob/main/docs/AI.md), [Animation](https://github.com/FAHTHIZ/gamut/blob/main/docs/ANIMATION.md), [Dialogue](https://github.com/FAHTHIZ/gamut/blob/main/docs/DIALOGUE.md)
  and [Sequencer](https://github.com/FAHTHIZ/gamut/blob/main/docs/SEQUENCER.md) cover the systems scripts most often drive.
