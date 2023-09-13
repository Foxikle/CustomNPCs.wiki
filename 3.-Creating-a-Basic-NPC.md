# Creating a Basic NPC

CustomNPCs provides an API to create an NPC from an external source. If you ever need to look at the javadocs, they can be found [here](https://docs.foxikle.dev).

To get started, make sure you initialize the NPCApi class in your `onEnable` method.

```java
@Override
public void onEnable() {
    NPCApi.initialize();
}
```

Now that you have initialized the API, you can create an NPC.
To create an NPC, you need to pass in a world to the NPC class constructor.
```java
NPCApi.NPC npc = new NPCApi.NPC(world);
```

From there you can modify the NPCs Armor/equipment, Resilience, (Whether or not the NPC persists on server restarts) Heading, Name, Skin, Actions, and Position.
Here is a what an NPC could look like.
```java
NPCApi.NPC npc = new NPCApi.NPC(player.getWorld())
                        .setName("&4I&c'&6m &aa&3n &bN&9P&dC&5!")
                        .setPostion(player.getLocation())
                        .setHeading(player.getYaw())            
                        .setHandItem(new ItemStack(Material.ENCHANTED_GOLDEN_APPLE))                    
                        .setResilient(false)
                        .setSkin(
                                "SomeSkin", 
"fraohiySrjIxZ1+1uHYIbYJkqNs8ITotUQ8IuJn5JNTgdHfDheI2W9giFDrbnxFrrHMrLf4gDOOn9KyB1o+eMOXeFcgff41lk4f876fc5UEsgXhjJrt+9+QkSDwXCGPCwp1tqUdW0KmlVDRSKuWGUvsDsW+S89YksDwSVuvu+VD753vU8Rc0y1+pj/p37DEX4CS27FLrlGT3z/PfBsa9wU5f+8hiOc7TqEroJGtQSz5z1/tpxNy0hQZPxOxoTuQ29GPmCIUeJ/ANnvJ+eScNoRtNcab34wY59AEIb2kN8urDgFdECcL5y5fROTgzP2flh+Q0ovJLxcL7SYFLoJTWfLorko5r/ew31eXEEB9L7C86nX4UzVcP1V0DQX8i2ZmnTuORIM6s9laf1uzkeCnlOe/gkfWmQ3F/SYM9xYxrEqkMedMdsQN6ZkcgliDq+8KSgfkygzu843+C8GxY5b1jkfgXOAJygoEfmQSKXDx6hGvzgKvigQ06XLjAdnAGVE3bc6R29JzRzLiUcPck3Kiqo2ZNiVpMShNrOSZi7btQPif50U2pGPAJtgIZ1o+vI38gldubHFxG6m0x5P9lmlFxMp5+255ru2dDwyhhPo3fBzefOKEJB+w431KvxDLq5+XBB25hY0jYMFCGaMLr0w/az0LkQTBFY6bUasuWywFPVtk=",                                
"ewogICJ0aW1lc3RhbXAiIDogMTY5NDU1NDg2OTk5NiwKICAicHJvZmlsZUlkIiA6ICJkYmE4OTUzOThiYTc0MzZlOTQ2YzVkZTk4N2UzZGVkNSIsCiAgInByb2ZpbGVOYW1lIiA6ICJTb21lQ29tbW9uIiwKICAic2lnbmF0dXJlUmVxdWlyZWQiIDogdHJ1ZSwKICAidGV4dHVyZXMiIDogewogICAgIlNLSU4iIDogewogICAgICAidXJsIiA6ICJodHRwOi8vdGV4dHVyZXMubWluZWNyYWZ0Lm5ldC90ZXh0dXJlL2YyMWVhMDU2MzNkM2UwZjRiY2EzOWYzMWQyZWM0MDk2YmY1NWIxOTdlZDg2OGQ4MzFmODFhZjM5NmExNDczYWYiCiAgICB9CiAgfQp9"
                        );
```
This will _create_ an NPC, but it will not spawn it. To spawn an NPC, simply call the `create()` method.
```java
npc.create();
```
This will create an NPC looking like this.

![The NPC created](https://cdn.discordapp.com/attachments/625466642784059422/1151309389328826408/image.png)

Congradulations you have created your NPC!