# Making your mod's items work with C&N Jewelry

This page explains how another mod can give its own (or vanilla) items C&N Jewelry sockets,
choose which gems fit into them, and set where the gems are drawn on the model.
All examples come from the `canjewelryexample` mod.

Almost everything can be done two ways: with a **JSON patch** or **from code**. Pick whichever
suits you; the result is the same.

| What | JSON | Code |
|---|---|---|
| Sockets and their tiers | `cansocketstiers` | `CANJewelryRegistry.RegisterDefaultSockets` |
| Sockets per item variant (metal etc.) | — | `CANJewelryRegistry.RegisterDefaultVariantSockets` |
| Gems of whole groups | `canGemGroups` | set the attribute in `AssetsFinalize`, or `RegisterItemGroupMembers` (see below) |
| Individual gems | `canAllowedGems` | set the attribute in `AssetsFinalize` |
| Where the gem is drawn on the model | `config/gemvisuals/*.json` files | — |

---

## 1. Sockets

### Reading the tiers

The tier array describes the item's sockets: **one number per socket**, and each number is the
**highest tier** of socket item that can be placed into that socket.

`[2, 3]` — two sockets: the first takes a socket item of tier 2 or lower, the second tier 3 or lower.

### JSON

`assets/canjewelryexample/patches/hoe.json`:

```json
[
  {
    "op": "addmerge",
    "path": "/attributes",
    "file": "game:itemtypes/tool/hoe.json",
    "dependsOn": [ { "modid": "canjewelry" } ],
    "value": {
      "cansocketstiers": [ 2, 3 ]
    }
  }
]
```

`dependsOn` makes the patch optional: without C&N Jewelry installed it is simply skipped.

### Code

```csharp
public override double ExecuteOrder() => -1.0;

public override void StartPre(ICoreAPI api)
{
    // Two sockets, each taking a socket item of tier 2 or lower.
    CANJewelryRegistry.RegisterDefaultSockets("game:cleaver-*", 2, 2);
}
```

### Sockets per item variant

When the socket layout depends on the material:

```csharp
CANJewelryRegistry.RegisterDefaultVariantSockets("game:shears-*", "metal", new Dictionary<string, int[]>
{
    { "copper", new[] { 1 } },
    { "iron",   new[] { 2, 1 } },
    { "steel",  new[] { 3, 3 } },
});
```

- The key (`"metal"`) is looked up on the stack attributes first, then among the item's code variants.
- Values not listed get no sockets.
- Registering the same item code again replaces the whole entry.

### When to register

Register in `StartPre` with an `ExecuteOrder()` lower than the core's (`-1.0` in the example).
Then the entries also land in the C&N Jewelry config on the first start. A later registration
still works in game, but reaches the config file only from the next start — the core logs a
warning about it.

---

## 2. Which gems fit

### Item groups

The C&N Jewelry config has item groups (`item_groups`) — sets of item code fragments:

| Group | Contains (examples) |
|---|---|
| `mining` | `pickaxe`, `shovel`, `tunneler` |
| `melee` | `halberd`, `mace`, `spear`, `longsword`, `falx`, `blade`, `dagger`… |
| `armor` | `brigandine`, `plate`, `chain`, `scale`, `greenwich-*`, `viking-*`… |
| `shield` | `shield`, `buckler`, `forlorn-shield` |
| `ranged` | `bow`, `tbow-compound`, `firearm-`, `bow-ranger`, `bow-yager`… |
| `jewelry` | empty by default — filled by jewelry mods |

Every gem in the config has a list of items it fits into. A gem counts as a **gem of a group**
when its list covers the whole group (or references it as `$mining`).

Gems per group with the default config:

| Group | Gems |
|---|---|
| `mining` | corundum, quartz, berylbixbite, corundumsapphire |
| `melee` | fluorite, garnetgrossular, tourmalineschorl, amethyst |
| `armor` | diamond, emerald, lapislazuli, malachite, olivine, uranium, berylaquamarine, garnetandradite, spinelred, topazamber, topazblue, tourmalinerubellite, tourmalineverdelite, amethyst |
| `shield` | same as `armor`, minus malachite, topazamber, topazblue, tourmalinerubellite |
| `ranged` | none by default |
| `jewelry` | depends on the installed jewelry mods |

> This is all server config. An admin can change it, and the set of gems changes with it.
> If you need a specific gem for sure, put it in `canAllowedGems`.

### `canGemGroups` and `canAllowedGems`

- `canGemGroups` — the item accepts the gems of the listed groups. The item itself is **not**
  added to any group.
- `canAllowedGems` — individual gems on top of the groups.

JSON (hoe):

```json
"value": {
  "cansocketstiers": [ 2, 3 ],
  "canGemGroups": [ "mining", "melee" ],
  "canAllowedGems": [ "diamond", "topazblue", "malachite" ]
}
```

Code (saw) — the same thing, written into the item's attributes:

```csharp
public override void AssetsFinalize(ICoreAPI api)
{
    base.AssetsFinalize(api);

    foreach (Item item in api.World.SearchItems(new AssetLocation("game:saw-*")))
    {
        if (item.Attributes == null) item.Attributes = new JsonObject(new JObject());
        item.Attributes.Token[CANJewelryAttributes.GemGroups] = new JArray("melee");
        item.Attributes.Token[CANJewelryAttributes.AllowedGems] = new JArray("amethyst", "quartz");
    }
}
```

This runs on both the server and the client. The server decides whether a gem may be
encrusted; the client reads the same attributes to show the fitting gems in the jeweler set
dialog. The server sends item type attributes to the client on join anyway, so both sides agree.

### `RegisterItemGroupMembers` — a different mechanism

```csharp
CANJewelryRegistry.RegisterItemGroupMembers("melee", "cleaver-");
```

This **adds the item to a config group**. Gems whose config entry references `$melee` now fit
the cleaver. Differences from `canGemGroups`:

- the item shows up in the server config, where an admin can remove or retune it;
- if a gem lists the group's items one by one instead of referencing `$melee`, a new group
  member can make that gem stop "covering" the group.

For "this item simply accepts the gems of a group", `canGemGroups` is the simpler choice.

### Gem codes

`diamond`, `corundum`, `emerald`, `fluorite`, `lapislazuli`, `malachite`, `olivine`,
`olivine_peridot`, `quartz`, `uranium`, `ruby`, `citrine`, `amethyst`, `topaz`, `pearl`,
`berylaquamarine`, `berylbixbite`, `corundumruby`, `corundumsapphire`, `garnetalmandine`,
`garnetandradite`, `garnetgrossular`, `garnetpyrope`, `garnetspessartine`, `garnetuvarovite`,
`spinelred`, `topazamber`, `topazblue`, `topazpink`, `tourmalinerubellite`, `tourmalineschorl`,
`tourmalineverdelite`, `tourmalinewatermelon`.

---

## 3. Where the gem is drawn (`gemvisuals`)

Put files into `assets/<your-modid>/config/gemvisuals/*.json`. C&N Jewelry reads this folder in
every mod by itself — nothing to register in code. Without a rule of your own, gems fall back to
a group rule or the global `default`, which on your model usually looks off.

### The simplest rule

```json
{
  "Match": [ "game:hoe-*" ],
  "Priority": 100,
  "Sockets": [
    {
      "Translation": { "X": 0.39, "Y": -0.233, "Z": 0.005 },
      "Rotation": { "X": 0.0, "Y": 0.0, "Z": 0.0 },
      "Origin": { "X": 0.5, "Y": 0.5, "Z": 0.5 },
      "Rotate": true,
      "ScaleXYZ": { "X": 0.35, "Y": 0.35, "Z": 0.35 }
    }
  ]
}
```

`Sockets[i]` is the pose of the gem in socket `i`. If there are fewer poses than sockets, the
missing ones come from the next matching rule.

### All fields

| Field | What it does |
|---|---|
| `Match` | Item codes. With a domain (`game:hoe-*`) the full code is matched, without one only the path. `*` is a wildcard |
| `Group` | Rule for a group: your own (`defineGroups`) or a config one (`armor`, `melee`, `mining`, `ranged`, `shield`) |
| `defineGroups` | Declares groups for poses only: `{ "examplecleavers": ["game:cleaver-*"] }` |
| `Priority` | Breaks ties between rules of the same level. Higher wins |
| `cut` | Only for one cut: `round`, `baguette`, `pear` |
| `size` | Only for one size: `1` normal, `2` flawless, `3` exquisite |
| `default` | Last-resort rule for items nothing else speaks for |
| `hidden` | No gems drawn on these items (sockets still work) |
| `Sockets` | Gem poses on the front side |
| `socketsBack` | Poses on the back side. Left out, the front is mirrored |
| `flip` | Whether a gem is drawn on the back side at all (on by default). Usually `false` for worn armor |
| `flipCenter` | The axis the back side is mirrored around |
| `attachElement` / `attachElementBack` | The shape element of worn gear the gem hangs off (only the `body` target) |
| `targets` | Separate poses for one target: `gui`, `hand`, `ground`, `body` |

### Which rule wins

1. Exact code (`hoe-bismuthbronze`)
2. Wildcard (`game:hoe-*`)
3. Group (`Group`)
4. `default`

Within one level, a rule written for a specific cut or size beats a general one; after that
`Priority` decides. Player files in `ModConfig/canjewelry/gemvisuals` get +1000 priority and
override mod rules.

### Opening the gem visual debug menu

1. Be in creative mode, or have the `controlserver` privilege.
2. Hold the item with sockets in the active hotbar slot.
3. Press **Shift + G** (hotkey "CAN Jewelry gem visual debug").

### Tuning a pose

1. In game, tune the gem pose in the debug menu and press **Export JSON** — the file appears in
   `VintagestoryData/ModConfig/canjewelry/gemvisuals/`, e.g. `hoe-bismuthbronze.json`.
2. Copy it into `assets/<your-modid>/config/gemvisuals/` of your mod.
3. If all variants share one model, replace the exact code in `Match` with a wildcard
   (`"hoe-bismuthbronze"` → `"game:hoe-*"`). For a variant with a different model, add a
   separate file with its exact code — it overrides the wildcard.
4. Delete the exported file from `ModConfig`, or it keeps overriding your mod and you won't see
   what the mod itself ships.

### Examples in `canjewelryexample`

| File | Shows |
|---|---|
| `hoe.json` | One pose for every hoe via a wildcard |
| `cleavers.json` | An own group (`defineGroups`) and an explicit `socketsBack` |
| `cleavers-pear-size3.json` | A separate pose for the `pear` cut, size 3 |
| `shears-hidden.json` | Sockets work, but no gems are drawn on the model |

---

## 4. For your own jewelry

These attributes are only for items with their own model that show the gems themselves.
Vanilla tools and weapons don't need them.

| Attribute | What it does |
|---|---|
| `canGemAttribute` | Where the gem is written on the stack: `"single"` — one for the whole item (`gem` attribute), `"indexed"` — one per socket (`gem_1`…`gem_N`). Left out — nothing is written |
| `canGemsInOwnShape` | `true` — the item's shape draws the gems itself, the core draws none on top |
| `canMaterialAttrKeys` | Which stack attributes name the item's material, in priority order. From code: `CANJewelryRegistry.RegisterMaterialAttributeKeys` |



