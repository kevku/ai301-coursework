# Closing the Issue for GTNH Minecraft Modpack of Tank Cart Recipe

## Overview
I worked on a issue for a popular Minecraft Modpack with close to 2 millions downloads called Greg Tech New Horizons. The issue that was mentioned on the GTNH repo that dealt with the crafting recipe of the `Railcraft` mod called the `tank cart`. The recipe that required to craft the `tank cart` was a `wrench`, `screwdriver`, `hammer` from the `GregTech` mod, `tank` from the `BC Factory` mod, and a `minecart`. This recipe was changed for the purpose of improving the modpack's progression and user experience. The issue that arose from changing the recipe was that the uncrafting of the `tank cart` would give back a `iron tank gauge` from `Railcraft` instead of the `tank` from `BC Factory`. Throughout working on this project, I've used most if not all the tools that were developed through the Codepath course. This is the link to the [PR](https://github.com/GTNewHorizons/Railcraft/pull/133/changes).

## What happened
During the creation of the main tools like `tool-scout`, `repro-check`, and `pr-precheck`. The rubric ideas were created by me and used Claude to help generate and refine the broad checks I wanted to add for each of the skills. I used Claude to help refine because sometimes my wording may be weighed more heavily than others. Additionally during the testing phases, it helps analyze which wording or phrasing I need to change to pass the tests, and meet personal requirements. Some of these personal requirements would be the languages I'm interested, types of projects I would like to contribute, and what type of skills I'm trying to develop. The `tool-scout` was used to verify whether some of the issues I chose on the issue selection site is valid. For example I originally wanted to work on issues that were part of the  `PrismLauncher` organization. The `issue-scout` was able to check that in the `Contribution` section that "Any contribution - be it an issue report or a pull request - which is created by, documented by, or aided by AI/LLM usage will typically be closed and locked without further discussion". Then I was able to use it on the `tank cart recipe` issue to verify that it was a good issue to work on. Since this is a modpack, the only way of reproducing was from launching the game, and uncrafting the `tank cart` to see that I was able to reproduce the issue of receiving a `iron tank gauge` instead of the `tank`. I documented the process of downloading the `Prism Launcher` to help launch the `GT New Horizons` modpack and dragging the official modpack into the launcher to run it. Then I took screenshots to document the process which were the recipe of the `tank cart`, before uncrafting and after uncrafting as shown in the issue video. After documenting the process of the reproduction, I started exploring how a modpack works together, and then finding the localized issue. Within the issue someone already gave a hint of where to start looking which was the `Railcraft` mod in the `EnumCart.java` file and at the function of the `getContents()`. It contained the code of: 
``` java
@Override
    public ItemStack getContents() {
        switch (this) {
            case TANK:
                if (EnumMachineBeta.TANK_IRON_GAUGE.isAvaliable()) return EnumMachineBeta.TANK_IRON_GAUGE.getItem();
            default: {
                if (contents == null) return null;
                return contents.copy();
            }
        }
    }
```
I changed the function to just`return contents.copy();` because this is part is needed for uncrafting and we can omit the switch case as during the init of the cart, the set contents function is called.
The issue with this was that the GTNH modpack does have the `iron tank gauge` enabled for other uses, but this forces the uncrafting recipe to always return the `iron tank gauge`. Then with the help with the comment saying using a Java API or changing the config to set the content to the `tank` from `BC Factory`, I learned that I had to go to the `NewHorizonsCoreMod` to call the `setContent()` function to replace the `iron tank gauge` to the `tank` because this mod has context of other mods and knows how to pull items from other mods.
``` java
addShapedRecipe(
                getModItem(Railcraft.ID, "cart.tank", 1, 0),
                "craftingToolHardHammer",
                getModItem(BuildCraftFactory.ID, "tankBlock", 1, 0),
                "craftingToolWrench",
                null,
                getModItem(Minecraft.ID, "minecart", 1, 0),
                null,
                null,
                "craftingToolScrewdriver",
                null);
EnumCart.TANK.setContents(getModItem(BuildCraftFactory.ID, "tankBlock", 1, 0)); // <--- Line to set tank
```

This is the Diff of `EnumCart.java`:
``` diff
diff --git a/src/main/java/mods/railcraft/common/carts/EnumCart.java b/src/main/java/mods/railcraft/common/carts/EnumCart.java
index 538930cec1..32a23a3762 100644
--- a/src/main/java/mods/railcraft/common/carts/EnumCart.java
+++ b/src/main/java/mods/railcraft/common/carts/EnumCart.java
@@ -18,7 +18,6 @@
 
 import cpw.mods.fml.common.registry.EntityRegistry;
 import mods.railcraft.api.carts.locomotive.LocomotiveRenderType;
-import mods.railcraft.common.blocks.machine.beta.EnumMachineBeta;
 import mods.railcraft.common.core.Railcraft;
 import mods.railcraft.common.core.RailcraftConfig;
 import mods.railcraft.common.plugins.forge.RailcraftRegistry;
@@ -100,14 +99,8 @@ public void setContents(ItemStack stack) {
 
     @Override
     public ItemStack getContents() {
-        switch (this) {
-            case TANK:
-                if (EnumMachineBeta.TANK_IRON_GAUGE.isAvaliable()) return EnumMachineBeta.TANK_IRON_GAUGE.getItem();
-            default: {
-                if (contents == null) return null;
-                return contents.copy();
-            }
-        }
+        if (contents == null) return null;
+        return contents.copy();
     }
 
     @Override
```
This is the Diff of `ScriptRailcraft.java`
``` diff
diff --git a/src/main/java/com/dreammaster/scripts/ScriptRailcraft.java b/src/main/java/com/dreammaster/scripts/ScriptRailcraft.java
index fe9faa388..69e218b36 100644
--- a/src/main/java/com/dreammaster/scripts/ScriptRailcraft.java
+++ b/src/main/java/com/dreammaster/scripts/ScriptRailcraft.java
@@ -55,6 +55,7 @@
 import gregtech.api.util.GTRecipeConstants;
 import gregtech.api.util.GTUtility;
 import mods.railcraft.api.crafting.RailcraftCraftingManager;
+import mods.railcraft.common.carts.EnumCart;
 import thaumcraft.api.ThaumcraftApi;
 import thaumcraft.api.aspects.Aspect;
 import thaumcraft.api.aspects.AspectList;
@@ -1014,6 +1015,7 @@ public void loadRecipes() {
                 null,
                 "craftingToolScrewdriver",
                 null);
+        EnumCart.TANK.setContents(getModItem(BuildCraftFactory.ID, "tankBlock", 1, 0));
         addShapedRecipe(
                 getModItem(Railcraft.ID, "tool.steel.shears", 1, 0),
                 "plateSteel",
```

## Limitations and what's next

### Limitations of the Project
This issue is relatively small and I purposely chose this scale because it would be my first public contribtution and many players play this mod pack from the changes I make. If the recipe were to change, the for the sake of the modpack, it will require 2 PRs due to separation of the mods specifically `Railcraft` and `NewHorizonsCoreMod`. Additionally there is no proper structure of claiming an issue or closing the issues. These repos don't necessarily follow 'standard' conventions and the skills will need to adapt and may not cover every single checks. Furthermore, I've played the mod pack before but not an expertise at every single mod nor do I know about good balances, so this issue was a good starting point. 

### Limitations of Skills
One of the limitation of the `ship-gate` skill was that it can only focuse on one repo which most projects are, but working on this project required me to have an overview of 2 repos. As for the `repro-check` and the `pr-precheck` skills, it can't run End to End (E2E) testing as those are for long term focus on one particular project and something than can be monitored which is why it can't do the uncrafting in game. As for token usage, the unit tests are more cost efficient since it's executing commands rather than navigating a UI. What I found a bit challenging were finding checks and the wording for rubric such that they apply to all repos, but at the same time not too generic on the wording.

### What's next
Currently, both of my PRs are closed and my changes are merged. I believe that working on this issue was relatively low stakes since it was a `good first issue` and it is part of the gaming community. When I checked the GTNH Discord and previous PRs it seems very lax and less formal. People in the community seems like they wanted to help each other and wanted to improve the modpack. For future issues I might want to look for similar issues within the organization, but I may expand to more larger tools as most of the mod packs are minor fixes. I would like to implement a small feature in the next repo and utilize the same skills to ensure that I'm professional and develop my skills in backend.