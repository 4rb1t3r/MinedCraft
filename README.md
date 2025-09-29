### Custom compiled version of:
https://github.com/miles352/meteor-stashhunting-addon.git

- [x] **Updated Gradle Properties** → Minecraft 1.21.8, Meteor 1.21.8, Fabric API 0.129.0, Baritone 1.15.0  
- [x] **Moved Xaero Mods out of Gradle** → now user-installed via `.minecraft/mods` instead of auto-fetched  
- [x] **Baritone Dependency Updated** → `modCompileOnly` for build, `modRuntimeOnly` for runtime (optional)  
- [x] **Added Runtime Checks** → prevent crashes if Baritone/Xaero missing (`FabricLoader.isModLoaded()`)  
- [x] **ElytraFlyPlusPlus Fixes** → registry manager API changes, pitch/yaw lock improvements, obstacle passing, fake fly durability fixes  
- [x] **Stash Finder Updates** → removed deprecated `description()` calls, replaced with `Text.literal()`  
- [x] **Fabric Mod Metadata** → added `depends` vs `recommends` in `fabric.mod.json` for soft-fail dependencies  
- [x] **Jar Rename Support** → `archivesBaseName` + `version` in `build.gradle` control final `.jar` name  
- [x] **Build Instructions** → `./gradlew clean build` → jar in `build/libs/`  
- [x] **Optional Mods Documented** → Baritone, Xaero’s Minimap, Xaero’s World Map listed for extra features  





"depends": {
    "minecraft": ">=1.21.4",
    "fabricloader": ">=0.16.0",
    "fabric-api": ">=0.83.0",
    "meteor-client": ">=1.21.5"
  },

  "recommends": {
    "baritone": ">=1.15.0",
    "xaerominimap": "*",
    "xaeroworldmap": "*"
  }
