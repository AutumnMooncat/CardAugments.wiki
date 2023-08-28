### Custom Bans
You may have certain cards which are broken (mechanically or balance wise) with certain Modifiers. A new feature has been added to allow defining custom bans via a modifier ID and a predicate.

Example: Prevents Eternal Fire from receiving Aberrant Mod
```java
CardAugmentsMod.registerCustomBan(AberrantMod.ID, c -> c instanceof EternalFire);
```