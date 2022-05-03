## Introduction
This guide will help you create your very first custom item. We'll assume you have imported the project with maven (If you haven't, instructions are on the [readme](https://github.com/LoafOrc/ToasterAPI#readme)) and have added it to your plugin.yml. No code is required to setup ToasterAPI, it will automatically set itself up.

## Making our own Custom Item
First you'll need to figure out what you want to make. In this tutorial we'll make a sword that gives whatever it hits poison, and when the player holding the item right clicks it will heal them.
Create a new Java Class, name it your item. Go ahead and extend your new class from `CustomItem`.
```java
public class TutorialItem extends CustomItem {
    
}
``` 
## Adding a recipe
You'll notice a red underline appears under your class, that's because we haven't given ToasterAPI a recipe. You can add a custom [recipe](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/Recipe.html) for your item, but we won't be doing that in this tutorial and will instead be using ToasterAPI's `/creativemenu`. We will go ahead and tell ToasterAPI that we don't want a recipe by overriding the `getRecipe()` function and returning null.
```java
public class TutorialItem extends CustomItem {
    @Override
    protected Recipe getRecipe(NamespacedKey namespacedKey) {
        return null;
    }
}
```
## Dressing up our item
Now we'll initialise the item by using a constructor. This is where we tell ToasterAPI how our item looks, what rarity it is, what its name is, and what plugin it is from. How our item looks is determined by a [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/material/package-summary.html).  While it is technically possible to make our texture custom, we won't be doing that here. Our item will look like a gold sword. We'll call it `Sword Of Death` and it will be a legendary item. The most important part is the _id_. ToasterAPI uses the item id as a unique identifer for many things including detecting our item. Usually an ID will be all lowercase and have underscores instead of spaces.the item name
```java
public class TutorialItem extends CustomItem {
    public TutorialItem(JavaPlugin plugin) {
        super(plugin, Rarity.LEGENDARY, "sword_of_death", Material.GOLDEN_SWORD, "Sword Of Death");
    }

    @Override
    protected Recipe getRecipe(NamespacedKey namespacedKey) {
        return null;
    }
}
```
## Adding it to the game
To make sure that we've done everything correct we'll add it into the game. In your main plugin class (the one that extends from `JavaPlugin`) we need to  make sure that ToasterAPI knows about this item. Missing this step will make the item not appear in game. We need to pass in the plugin that is creating it so items can be grouped together. Add `new <your class name>(this);` into your main plugin class.
```java
public class ExamplePlugin extends JavaPlugin {
    @Override
    public void onEnable() {

        // ...

        new TutorialItem(this);
        
        // ...
    }
}
```
## Adding functionality
After building your plugin, running `/creativemenu` the item should now appear in the menu. If you grab it out and try to use it, you'll notice that the item doesn't do anything special or custom. Here's where we program the logic for the item. ToasterAPI provides events for right clicking the item, left clicking the item and hitting an entity with the item. We'll start by making our sword give poison to whoever we hit. We override a function that passes  an [event](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/EventHandler.html). For the `entityHit()` function we override it gives us a [EntityDamageByEntityEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageByEntityEvent.html) event.
```java
public class TutorialItem extends CustomItem {
    public TutorialItem(JavaPlugin plugin) {
        super(plugin, Rarity.LEGENDARY, "sword_of_death", Material.GOLDEN_SWORD, "Sword Of Death");
    }

    @Override
    protected Recipe getRecipe(NamespacedKey namespacedKey) {
        return null;
    }

    @Override
    public void entityHit(EntityDamageByEntityEvent event) {
        ((LivingEntity) event.getEntity()).addPotionEffect(new PotionEffect(PotionEffectType.POISON, 60, 2));
    }
}
```
Now when ever we hit the entity is given poison for 3 seconds (because 20 ticks is 1 second, and the effect lasts for 60 ticks) at level 3 (1.66 hearts per second). However we still want to heal the player when they right click. `rightClick()` gives us a [PlayerInteractEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerInteractEvent.html). Again we override the function.
```java
public class TutorialItem extends CustomItem {
    public TutorialItem(JavaPlugin plugin) {
        super(plugin, Rarity.LEGENDARY, "sword_of_death", Material.GOLDEN_SWORD, "Sword Of Death");
    }

    @Override
    protected Recipe getRecipe(NamespacedKey namespacedKey) {
        return null;
    }

    @Override
    public void entityHit(EntityDamageByEntityEvent event) {
        ((LivingEntity) event.getEntity()).addPotionEffect(new PotionEffect(PotionEffectType.POISON, 60, 2));
    }

    @Override
    public void rightClick(PlayerInteractEvent event) {
        event.getPlayer().setHealth(event.getPlayer().getHealth()+6);
    }
}
```
Now the player right clicks and gets 3 hearts back.

## Conclusion
You've just created your very first custom item. That wasn't so hard was it? If you'd like more functionality, you can implement listeners and create an event handler.
