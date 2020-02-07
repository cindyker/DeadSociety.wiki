# Methods

## ▒▒ Message

Available MessageType types: **TITLE, ACTION_BAR, CHAT, NONE**

Do not forget to add send(); after the method, else it will not be sent.

Method review:

```
new Message(Player player, MessageType type, String message).send();
```

Send a message without configuration:

```
new Message(player, MessageType.TITLE, "Hello!").send();
```

Send a message with configuration:

```
MessageType.valueOf allow you to get a MessageType enum from a string but it has to be exactly the same as the enum type.

MessageType type = MessageType.valueOf(getConfig().getString("my-message-type");
String message = getConfig().getString("my-message");

new Message(player, type, message).send();
```
Config should look like this:

```
my-message-type: "TITLE"
my-message: "Hello"
```

Now if this is correct and you haven't made anything wrong or forgot about to add .send() after the method, it should print you out "Hello" with a Title.


## ▒▒ ItemBuilder

To create an ItemStack is really easy, let's say we want to make a custom Diamond Sword.

Do not forget to add build(); after you done, else it will not create it or give you the ItemStack.

Method review:

```
new ItemBuilder(<Material>).build();
```

This will create you a simple ItemStack with the Material you set.

If you want it to have custom name & lore or anything else that you want to add you can also do that.

Here is an example of a custom Diamond Sword:

```
    public static final ItemStack CUSTOM_SWORD = new ItemBuilder(Material.DIAMOND_SWORD)
            .setName(ChatColor.GOLD + "Custom Diamond Sword")
            .setLore(new String[]{ChatColor.GRAY + "This is a lore"})
            .addLineToLore(new String[]{ChatColor.GRAY + "This is also a lore but added new line to it"})
            .build();
```

Now we created an ItemStack of a custom diamond sword with 1 name and 2 custom lores. 

Now, if you try to give this ItemStack, it will not work, you will need to add an amount.

If you want to give this ItemStack:

```
ItemStack i = <YourClass>.CUSTOM_SWORD;
i.setAmount(<amountToGive>);

player.getInventory().addItem(i);
```

If you don't really want to do setAmount the whole time, you can create your own methods and take it with an Amount or without Amount. It's basically up to you of how you really want this to work.

If you want to set the amount in the field, you can also do that, but, if you try to check if a player has this custom item on its hands, then it will probably not work if you set the amount.

So what i have made is 2 methods to get the custom item and another method to check the custom item.

# Events

## ▒▒ EntitySensorExplodeEvent
This event activates when a living entity stands or located on a sensor.

I have made this event to work only when the option from the config is true.

You can always fix that by yourself and make it to work even without the configuration, but this event is mostly created for people who want to add more. 

This event works only for entities. You might want to cancel it when a custom entity stands or located on a sensor, or cancel it when an entity has armor(examples)

This is an example how to cancel it when a custom zombie stands or located on a sensor.

```
    @EventHandler
    public void onEntitySensors(EntitySensorExplodeEvent event) {
        Zombie zombie = (Zombie) event.getEntity();
        if ((zombie != null) && (zombie.getCustomName().equals("MyCustomZombie"))){
            event.setCancelled(true);
        }
    }
```

## ▒▒ PlayerSensorExplodeEvent
This event activates when a player stands or located on a sensor.

I have made this event to work only when the option from the config is true.

You can always fix that by yourself and make it to work even without the configuration, but this event is mostly created for people who want to add more. 

This event works only for players. You might want to cancel it when a player has a custom armour and stands or located on a sensor, or maybe when someone has a permission that cancels the event like `sensors.avoid`. It really depends on your ideas.

This is an example:

```
    @EventHandler
    public void onPlayerSensors(PlayerSensorExplodeEvent event) {
        if (event.getPlayer().hasPermission("ds.sensors.avoid")) event.setCancelled(true);
    }
```

## ▒▒ PlayerTeleportZoneEvent

This event activates when the player gets teleported to a zone via command or a teleportation sign.

You can use `event.setCancelled(true)` to cancel the teleportation, send a message or whatever you want while the player is teleporting in a zone.

```
    @EventHandler
    public void onTeleport(PlayerTeleportZoneEvent event) {
        event.setCancelled(true);
    }
```

## ▒▒ PlayerThirstLevelChangeEvent
This event activates when the player thirst changes.

You can use `event.setCancelled(true)` to cancel thirst consumption. Why cancel thirst consumption? because you might want to create your own method to cancel thirst consumption.
For example, when a player has a custom Helmet, is flying or anything else you want to do.

But not only that, this event has also some custom methods that allow you to handle things better, such as:

- int - `event.getThirst()` - Get's player current thirst.

- bossbar - `event.getBossBar()` - Get's player thirst bossbar.

- void - `event.setWarningMessage(MessageType type, String warning)` - Sends a custom Warning Message.

- boolean - `event.isUnderSwimming()` - Checks if the player is under swimming.

- boolean - `event.notValidate()` - Checks if the player is null, dead, creative mode, spectate mode.

This is an example of what i use:

```
    @EventHandler
    public void onLevel(PlayerThirstLevelChangeEvent event) {
        if (event.isUnderSwimming(event.getPlayer()) || (event.notValidate(event.getPlayer()))) {
            event.setCancelled(true);
        }
    }
```

If you are wondering that you can't set your own warning messages because DeadSociety has already warnings from the configuration, this is not a problem, you can always set them to false and create your own with this custom event.

## ▒▒ PlayerInfectionEvent 

This event activates when a player is bitten, right before getting infected. 

You can use `event.setCancelled(true)` to cancel the infection.

```
    @EventHandler
    public void onInfection(PlayerInfectionEvent event) {
        if (event.getPlayer().hasPermission("your.own.permission")) event.setCancelled(true);
    }
```

## ▒▒ PlayerRadiationEffectsEvent

This event activates when a player is inside a radiation zone and has effects.

You can use `event.setCancelled(true)` to cancel the radiation effects.

```
    @EventHandler
    public void onRadiationEffects(PlayerRadiationEffectsEvent event) {
        if (event.getPlayer().hasPermission("your.own.permission")) event.setCancelled(true);
    }
```

## ▒▒ PlayerRewardEvent

This event activates when receiving a specific reward amount when killing a player.

You can use `event.setCancelled(true)` to cancel the reward and message. This is suggested when you want to set a new reward amount.

- void - `event.setRewardAmount(Double double)` - Set's player reward amount.

- double - `event.getRewardAmount()` - Get's player reward amount.

```
    @EventHandler
    public void onPlayerReward(PlayerRewardEvent event) {
        if (!event.getPlayer().hasPermission("your.own.permission")) return;

        event.setCancelled(true);
        event.setRewardAmount(event.getRewardAmount() * 5);
    }
```

## ▒▒ ZombieRewardEvent

This event activates when receiving a specific reward amount when killing a zombie.

You can use `event.setCancelled(true)` to cancel the reward and message. This is suggested when you want to set a new reward amount.

- void - `event.setRewardAmount(Double double)` - Set's player reward amount.

- double - `event.getRewardAmount()` - Get's player reward amount.

```
    @EventHandler
    public void onZombieReward(ZombieRewardEvent event) {
        if (!event.getPlayer().hasPermission("your.own.permission")) return;

        event.setCancelled(true);
        event.setRewardAmount(event.getRewardAmount() * 5);
    }
```