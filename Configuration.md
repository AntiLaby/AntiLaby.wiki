### The default configuration file of AntiLaby 1.11:
```yaml
# AntiLaby plugin by NathanNr, https://www.spigotmc.org/resources/21347/
AntiLaby:
  EnableBypassWithPermission: false
  LabyModPlayerKick:
    Enable: false
  Features:
    Disable:
      SATURATION_BAR: true
      CHAT: true
      GUI_ALL: true
      GUI_POTION_EFFECTS: true
      GUI_ARMOR_HUD: true
      GUI_ITEM_HUD: true
      TAGS: true
      ANIMATIONS: false
    Enable:
      BLOCKBUILD: false
      IMPROVED_LAVA: false
      CROSSHAIR_SYNC: false
      REFILL_FIX: false
  OldFeatures:
    Disable:
      FOOD: false
      GUI: false
      NICK: false
      EXTRAS: false
      ANIMATIONS: false
      POTIONS: false
      ARMOR: false
      DAMAGEINDICATOR: true
      MINIMAP_RADAR: true
  Update:
    AutoUpdate: true
  ConfigVersion: 2
  LabyModPlayerCommands:
  - '#These commands will be executed once if a player with LabyMod joins the server.'
  - '#If the player has the permission "antilaby.bypasscommands" the commands won''t
    be executed.'
  - '#You can use %PLAYER% to get the player''s name. Example (remove "#" to enable):'
  - '#/tellraw %PLAYER% {"text":"Welcome LabyMod player!"}'
```
### Antilaby 2.0:
AntiLaby 2.0 (formerly AntiLaby rework), will have a new config file (Addressed in [Issue #22](https://github.com/AntiLaby/AntiLaby/issues/22))