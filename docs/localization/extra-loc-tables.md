---
title: Extra Loc Tables
parent: Localization
---

By default, the game will not load any json files not present in the base game. To load additional json files, you can call `CustomLocTableManager.Register("TABLE.json");` with the name of your json file in your mod's initialize method.

```cs
    public static void Initialize()
    {
        Harmony harmony = new(ModId);
        harmony.PatchAll();

        CustomLocTableManager.Register("gadgets.json");
    }
```
