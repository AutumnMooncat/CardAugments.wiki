### Soft vs. Hard Dependency
If you are adding crossover content to a mod that already has its own content (such as a custom character that adds new character specific modifiers)...

_It is important that none of your crossover content should be accessed/referenced if Chimera Cards is not loaded._ 

This allows a soft dependency (adds content if Chimera Cards is loaded), rather than a hard dependency (the mod only works if Chimera Cards is loaded). 

You can check if Chimera Cards is loaded via `Loader.isModLoaded("CardAugments")`, and it is good practice to put all the registering into its own class that is only called if this is true. An example of this is shown further below.

If your content is something like a pack of new modifiers, which requires Chimera Cards to do anything, this can instead be done as a hard dependency (added to the `dependencies` in your ModTheSpire.json).

### Adding New Modifiers To The Pool
If you would like to add new modifiers to the pool, Chimera Cards can automatically set up a config and handle spawning for you if you register with it.
This should be done in your main mod file's `receivePostInitialize` method.

First you should register your mod with Chimera Cards as follows.

```java
CardAugmentsMod.registerMod(String modID, String modName);
```

The modID will be used by modifiers to know they belong to your config.

The modName will be used to create a config for your mod. Passing "My Mod" will have the config say "Enable My Mod Crossover Content"

To then add your modifiers, they need to be registered as well. This can be done one by one, or you can use an AutoAdd for it if you prefer.

```java
CardAugmentsMod.registerAugment(AbstractAugment modifier, String modID);
```

### Letting Your Character Use Orb Modifiers
If you would like your character to be able to receive Orb modifiers on their card without needing Prismatic Shard, you can register your character as an Orb user by passing your PlayerClass enum. This should also be done in `receivePostInitialize`.

```java
CardAugmentsMod.registerOrbCharacter(AbstractPlayer.PlayerClass pc);
```


### Example
In receivePostInitialize:
```java
        if (Loader.isModLoaded("CardAugments")) {
            AugmentHelper.register();
        }
```

```java
public class AugmentHelper {
    public static void register() {
        //Register mod
        CardAugmentsMod.registerMod(M10RobotMod.getModID(), CardCrawlGame.languagePack.getUIString(makeID("ModConfigs")).TEXT[0]);

        //Set M10 as an Orb user
        CardAugmentsMod.registerOrbCharacter(M10Robot.Enums.THE_MIO_ROBOT);

        //Can add modifiers manually
        CardAugmentsMod.registerAugment(new AimedMod(), M10RobotMod.getModID());
        CardAugmentsMod.registerAugment(new BombMod(), M10RobotMod.getModID());
        // etc...

        //Or use an autoadd
        new AutoAdd(M10RobotMod.getModID())
                .packageFilter("M10Robot.augments")
                .any(AbstractAugment.class, (info, abstractAugment) -> CardAugmentsMod.registerAugment(abstractAugment, M10RobotMod.getModID()));
    
    }
}
```