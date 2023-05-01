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
        CardAugmentsMod.registerAugment(new BombMod()), M10RobotMod.getModID());
        // etc...

        //Or use an autoadd
        new AutoAdd(M10RobotMod.getModID())
                .packageFilter("M10Robot.augments")
                .any(AbstractAugment.class, (info, abstractAugment) -> CardAugmentsMod.registerAugment(abstractAugment, M10RobotMod.getModID()));
    
    }
}
```