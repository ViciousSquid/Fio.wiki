Plugins add new gameplay to Fio — new placeable entity types, their I/O, runtime
behaviour, and editor tooling — **without editing the core editor or engine**.
Drop a package into the `plugins/` directory and it is discovered automatically
at startup. The same plugin can run in the editor's Play mode, the standalone
`.fiopak` desktop player, and the Android build.

This page is the reference for plugin authors. For a guided introduction see the
in-repo [`plugins/README.md`](https://github.com/ViciousSquid/Fio/blob/2.5.0.2209_Latest/plugins/README.md);
for the fully-documented source of every class and method see
[`plugins/api.py`](https://github.com/ViciousSquid/Fio/blob/2.5.0.2209_Latest/plugins/api.py).

> **API version: 1.4.0** (`plugins.api.API_VERSION`). Everything on this page
> ships today. A plugin can declare the minimum API it needs via `api_version`;
> the loader refuses a plugin that needs a newer host, with a clear message,
> instead of failing inside a hook — see
> [API versioning & dependencies](#api-versioning--dependencies).

> **The big idea.** Beyond the curated surface (entities, I/O, lifecycle hooks,
> and editor extensions), a plugin gets a **[host](#extending-the-engine-host--events)**
> — one object that reaches the engine — and an event bus the engine emits into.
> New behaviour is added by *listening and reacting*, not by editing the engine.
> New engine signals are a one-line `emit()`; plugins can subscribe to events
> that don't exist yet. This is the intended path for extension.

---

## Contents

- [Concepts at a glance](#concepts-at-a-glance)
- [Lifecycle](#lifecycle)
- [Extending the engine: host & events](#extending-the-engine-host--events)
- [Event catalog](#event-catalog)
- [Render hooks](#render-hooks)
- [Swappable renderers](#swappable-renderers)
- [Editor-UI extensions](#editor-ui-extensions)
- [Performance & the kill-switch](#performance--the-kill-switch)
- [Quick start: a complete plugin](#quick-start-a-complete-plugin)
- [API reference](#api-reference)
  - [`FioPlugin`](#fioplugin)
  - [`EditorAPI`](#editorapi-load-time)
  - [`RuntimeAPI`](#runtimeapi-per-play-session)
  - [`TickContext`](#tickcontext)
  - [`io_def`](#io_def)
- [Runtime services](#runtime-services)
- [The HUD](#the-hud)
- [The global key/value store](#the-global-keyvalue-store)
- [Property schemas](#property-schemas)
- [Reading held keys](#reading-held-keys)
- [API versioning & dependencies](#api-versioning--dependencies)
- [Reacting to enable/disable](#reacting-to-enabledisable)
- [Entity classes](#entity-classes)
- [The entity `type` contract](#the-entity-type-contract)
- [Enabling & disabling plugins](#enabling--disabling-plugins)
- [Packaging & distribution](#packaging--distribution)
- [Running outside the editor](#running-outside-the-editor)
- [Testing a plugin](#testing-a-plugin)
- [Design principles](#design-principles)
- [Shipped](#shipped)
- [Roadmap / proposed enhancements](#roadmap--proposed-enhancements)

---

## Concepts at a glance

| Term | What it is |
|------|-----------|
| **Plugin** | A Python sub-package of `plugins/` exposing a `FioPlugin` instance as module-level `PLUGIN` (or a `get_plugin()` factory). |
| **Entity** | An ordinary `Thing`/`Model` subclass the plugin registers so it can be placed, serialized, edited and rendered like a built-in entity. |
| **I/O** | Fio's input/output logic system. A plugin declares the inputs and outputs its entities expose, and registers handlers for the inputs. |
| **Manager** | The process-wide `PluginManager` singleton that discovers, loads, gates and dispatches plugins. |
| **Host object** | The `PluginHost` handed to each plugin's `connect()` — one reach into the engine plus its event bus. |
| **Events** | Named signals the engine emits (`play_start`, `player_damage`, …). Plugins subscribe via `host.on(...)`. |
| **Play host** | Whatever drives the play loop — the engine's `LogicThread` in the editor or `PlayerPluginHost` in the standalone player. |
| **Editor action** | A plugin-provided command exposed through Fio's editor/plugin menus. |
| **Entity wizard** | A plugin-provided creation dialog that gathers initial properties before an entity is placed. |
| **Singleton entity** | An entity type for which only one instance is allowed in a map. |

Everything a plugin touches at gameplay time hangs off one **`logic`** object:
`logic.things` (the scene entities), `logic.player` (camera/eye/angle/pitch),
`logic.io_manager` (fire outputs / register inputs) and
`logic.current_hud_message` (a single HUD prompt line).

---

## Lifecycle

```text
             load_plugins()                 (editor + engine + player, once)
                   │
                   ▼
        register(EditorAPI)  ── entities, I/O, properties, editor extensions
                   │
   play ──►  register_runtime(RuntimeAPI)  ── I/O input handlers
                   │
             on_play_start(logic)          ── build per-session state
                   │
             on_tick(logic, ctx)           ── every tick, after core interactions
                   │
             on_play_stop(logic)           ── restore anything you mutated