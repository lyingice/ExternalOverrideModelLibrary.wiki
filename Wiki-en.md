*English*  ·  [中文](Wiki-zh) | [English](Wiki-en)

---

# eoml — External Override Model Library

**Render-time layering for Minecraft item icons.** Driven by resource packs —
**no code required**.

Cross-loader library for **1.20.1 (Forge)**, **1.21.1 (NeoForge)** and **26.1.2 (NeoForge)**.

> **This is a library, not a content mod.** Installing it alone changes nothing — it is a
> *dependency* for resource packs and mods. To see it work right now, jump to
> [Quick start](#quick-start).

---

## Contents

- [Overview](#overview)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Reference: layer rules](#reference-layer-rules)
- [Reference: pattern trims](#reference-pattern-trims)
- [Reference: item & model overrides](#reference-item--model-overrides)
- [Client or server](#client-or-server)
- [Developers: extending eoml](#developers-extending-eoml)
- [FAQ](#faq)

---

## Overview

In vanilla, an item's icon is one image. eoml turns it into **an arbitrary stack of layers**,
each with its own condition.

```jsonc
// assets/mymod/eoml/layers/runeblade.json — just drop this into a resource pack
{
  "targets": ["mymod:runeblade", "#minecraft:swords"],

  "layers": [
    { "sprite": "mymod:runes/base_glow" },

    { "sprite": "mymod:runes/drawn_crown",
      "when": { "type": "eoml:item_property", "property": "minecraft:pull", "min": 0.65 } }
  ]
}
```

Layers are **accumulative** — list order is draw order. Conditions can be combined with
`all_of` / `any_of` / `none_of`.

### Four capabilities

| Capability | What it does | Data location |
|---|---|---|
| **Layer rules** | Any number of extra layers on any item icon, condition-gated | `assets/<ns>/eoml/layers/` |
| **Pattern trims** | Take over a vanilla trim pattern with your own sprite layer | `assets/<ns>/eoml/trim_patterns/` |
| **Item overrides** | Switch the whole item model by predicate | `assets/<ns>/overrides/item/` |
| **Model overrides** | Feed external model JSON to vanilla's own loader | `assets/<ns>/models/` |

Everything is read from the **resource stack**, so all sources are equal as far as
`ResourceManager` is concerned — priority is decided by vanilla's pack order.

---

## Installation

1. Download eoml for your version and drop it into `mods/`.
2. Launch the game (Forge 47.x for 1.20.1, NeoForge 21.1.x for 1.21.1, NeoForge 26.1.x for 26.1.2).

**Nothing will change yet** — that is expected. You need a resource pack next.

---

## Quick start

Three steps, five minutes.

### 1. Create the pack skeleton

```
your-resource-pack/
  pack.mcmeta
  assets/demo/eoml/layers/
```

`pack.mcmeta` depends on your version:

| Version | Content |
|---|---|
| 1.20.1 | `{"pack":{"description":"demo","pack_format":15}}` |
| 1.21.1 | `{"pack":{"description":"demo","pack_format":34}}` |
| 26.1.2 | `{"pack":{"description":"demo","min_format":[84,0],"max_format":84}}` |

> 26.1.2 **no longer uses `pack_format`**. A pack that only declares it shows as "broken".

### 2. Write one rule

`assets/demo/eoml/layers/sword.json`:

```json
{
  "targets": ["minecraft:diamond_sword"],
  "layers": [
    { "sprite": "minecraft:item/stick" }
  ]
}
```

Reusing a vanilla sprite keeps you from having to draw anything or touch the atlas —
the point is **to get the whole chain working first**.

### 3. Look in game

Enable the pack, hold a diamond sword — a stick should appear over it. Reload with
<kbd>F3</kbd>+<kbd>T</kbd> after editing.

**If nothing changed, search the log for `eoml`:**

- "loaded N layer rule(s)" — the rules were read
- "targets references a non-existent item id" — typo in an item name
- "layer leaf model not found" — wrong sprite path
- nothing at all — the pack is not enabled, or the folder layout is wrong

---

## Reference: layer rules

`assets/<ns>/eoml/layers/<any-name>.json`

| Field | Meaning |
|---|---|
| `targets` | `"#ns:tag"` or `"ns:item"`; matching any one applies the rule |
| `layers` | The layers to stack; **list order is draw order** |
| `layers[].sprite` | Sprite name in the atlas |
| `layers[].when` | Condition; omit for unconditional |
| `priority` | Ordering when several rules match, default 0 |

All layers share the same depth (z 7.5–8.5), so **order decides what covers what** —
they do not float above each other.

### Condition types

| `type` | Fields | Meaning |
|---|---|---|
| `eoml:always` | — | Always true |
| `eoml:variable_equals` | `name`, `value` | Variable equals a value |
| `eoml:variable_range` | `name`, `min?`, `max?` | Variable inside an **inclusive** range |
| `eoml:item_property` | `property`, `min?`, `max?` | Vanilla **and modded** item properties |
| `eoml:item_in` | `selectors` | Matches any tag/item |
| `eoml:all_of` / `any_of` / `none_of` | `conditions` | AND / OR / NOT |

### Built-in variables

No registration needed — resolved on demand:

| Variable | Value |
|---|---|
| `item` | Registered item id, e.g. `minecraft:diamond_sword` |
| `tag:<tag id>` | `"true"` / `"false"` |
| `property:<property id>` | Current value of that item property |

### Three things that trip people up

**① Context-dependent properties are always 0 in the inventory.**

`pulling` / `pull` / `brushing` only evaluate while you are **holding** the item —
the GUI render path passes no entity. `damage` / `count` are unaffected.

**② `damage` is the *consumed* ratio; bigger means closer to breaking.**

A diamond sword has 1561 durability, so the smallest step is about `0.00064`.
To mean "has been used at all", use a tiny lower bound such as `0.0001` —
`0.01` would require 16 points of damage.

**③ Make sure a tag actually exists before using it.**

A rule targeting a non-existent tag **never matches**, and it looks exactly like
"the condition just isn't satisfied". (Among vanilla 1.21.1's 128 item tags there is
`arrows` and `swords`, but no `bows`.)

---

## Reference: pattern trims

`assets/<ns>/eoml/trim_patterns/<any-name>.json`

```jsonc
{
  "pattern": "tcr:core",
  "layer": "tcr:trims/items/core_<slot>_trim_<material>",
  "groups": [
    { "name": "sword", "items": ["#minecraft:swords"] },
    { "name": "axe",   "items": ["#minecraft:axes"],
      "layer": "tcr:trims/items/core_axe_special_<material>" }
  ]
}
```

| Placeholder | Value |
|---|---|
| `<slot>` | The matched group name |
| `<material>` | The trim material's assetName |
| `<pattern>` | Path part of the pattern's registry id |
| `<base>` | Last path segment of the base sprite (for multi-stage items like bows) |

**Two levels**: the top-level `layer` is the default, `groups[].layer` overrides it.
A group with neither is rejected at **parse time** rather than silently not drawing.

**You still have to provide**: the trim sprite itself, and its declaration in
`assets/minecraft/atlases/blocks.json` (the atlas is stitched at startup, so a
datapack cannot replace this).

> 26.1.2 does not support `<slot>` or `<base>` yet (no access to the base sprite
> or equipment slot at render time).

---

## Reference: item & model overrides

### Item overrides

`assets/<ns>/overrides/item/<path>.json` — switch the entire item model by predicate.

**1.20.1 / 1.21.1** (identical to the vanilla `overrides` block):

```json
{
  "overrides": [
    { "predicate": { "minecraft:damage": 0.25 }, "model": "demo:item/sword_chipped" }
  ]
}
```

**26.1.2** (the vanilla `items` format):

```json
{
  "model": { "type": "minecraft:model", "model": "demo:item/custom_sword" }
}
```

> Same path, different content — deliberately. The item model system was rewritten in
> 1.21.4, so a single pack could never be portable across these versions anyway.

### Model overrides

Use the vanilla path `assets/<ns>/models/...` — that mechanism already exists.
eoml additionally offers a shortcut that injects `config/eoml/overrides/` as a pack.

---

## Client or server

**Client-side in practice.** All definitions live on the client, so it **works on vanilla
servers** — no server-side install and no datapack required.

---

## Developers: extending eoml

Other mods can expose their own concepts as **variables**, so pack authors can use them in
conditions **without writing any code**.

```java
// In your @Mod constructor
EomlPlugins.register(new MyEomlPlugin());

public final class MyEomlPlugin implements EomlPlugin {
    @Override public String name() { return "mymod:runes"; }
    @Override public void onLoad() {
        EomlLayers.registerVariableProvider((stack, sink) -> {
            Rune rune = stack.get(MyRunes.RUNE);
            if (rune != null) sink.put("rune", rune.type().getPath());
        });
    }
}
```

Plugins are invoked on `FMLLoadCompleteEvent` — after **every** mod's constructor has
run, so there is no ordering problem. A failing plugin only affects itself.

### Cross-version: which classes share a fully qualified name

| Package | Same on all 3 | Shared code possible |
|---|---|---|
| `com.lyingice.eoml.api` (`EomlPlugin` / `EomlPlugins`) | ✅ | ✅ |
| `com.lyingice.eoml.api.layer` (`LayerVariables` / `LayerCondition` / `LayerConditionRegistry`) | ✅ | ✅ Conditions are pure strings, so they can be version-agnostic |
| `com.lyingice.eoml.client.layers` (`EomlLayers`) | ✅ | ✅ The call site can be shared |
| `<loader>.client.layers` (`LayerEngine` etc.) | ❌ | ❌ Implementation detail, not public API |

**Typical layout**: condition types in a shared source set; variable provider *implementations*
per version (they read NBT or data components — a difference in Minecraft itself).

Full API reference and the behavioural differences between the three versions live in the
repository's `README.md`.

---

## FAQ

**Installed it and nothing happened?**
Expected. eoml ships no content; a resource pack has to define something.

**Wrote a rule but it does nothing?**
① Is the pack enabled, did you press <kbd>F3</kbd>+<kbd>T</kbd>? → ② Search the log for
`eoml` and look for the "loaded N rules" line → ③ Any "non-existent item id" warning?
→ ④ Any "layer leaf model not found" warning?

**The layer does not react while I'm drawing a bow?**
Draw-progress properties are only evaluated while you are **holding** the item.

**Can I add layers to blocks?**
No — this feature targets item icons only. Blocks use the vanilla `models/` path.

**Can I put it in a modpack?**
Yes, no permission needed.

---

## Links

- Repository: <!-- TODO -->
- Issue tracker: <!-- TODO -->
- License: <!-- TODO -->
