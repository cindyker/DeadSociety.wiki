# Perks Information & Tips

* Users are able to receive perks only when having the permission.

* For now, perks are based on a random chance percentage. You can set the perks chance in the `perks-chance` option in the `config.yml`.

* The max amount of time for a perk removal is 20 minutes(1200 seconds). 

* You can set the time in the `perks-remove-time` option in the `config.yml`. Unfortunately, so far you are not able to set a specific time removal for a perk when receiving it from the ground or instantly. Thankfully, you are able to do that only on signs.

* You are also able to have `RANDOM(Perks Line)` in the signs to give a random perk.

# Perk Receive Types

* **DROP** - Allows the users when killing players or mobs to drop a perk and receive it from the ground.

* **INSTANT** - Allows the users when killing players or mobs to receive a perk instantly than getting it from the ground.

# All the available Perk Types (Latest Version)

## Non-one-time use.

* **INSTA_KILL** - Allows the users to kill zombies instantly(Guns supported too).

* **DOUBLE_REWARD** - Allows the users to receive a double-reward amount when killing players or zombies.

* **DAMAGE_RESIST** - Allows the users to have a damage resistance when getting attacked by mobs or players.

* **IMMUNE** - Allows the users to be immune to zombie infection bites and radiation zone effects.

## One-time use.

* **MAX_HEALTH** - Sets the users health back to max.

* **MAX_HUNGER** - Sets the users hunger back to max.

* **MAX_THIRST** - Sets the users thirst back to 100%

# Perk Signs - Vault / Economy

**The only thing you have to do is to apply an existing perk type, time in seconds and price.**

Users with `ds.perk.sign.use` can use the signs for 
purchasing perks and `ds.perk.sign.infinite` permission to allow them purchase as many perks as they want without withdrawing any money from their balance account.

![](http://i63.tinypic.com/1e1lox.png)

# FAQ

**Am i able to choose what perks i want to use on my server than having all of them?** <details><summary>Answer</summary><p>
Yes, you are able to choose what perks you want in the `available-perks` option in the `config.yml`.
</p></details>

**What's one-time use and non-one-time use?** <details><summary>Answer</summary><p>
Some of the perks are `one-time use` and `non-one-time use` on receiving. 
That means:

* **MAX_HEALTH** - Used only once when receiving this perk because it sets your health to max.

* **IMMUNE** - Used for a specific time since it allows you to be immune to zombie infection bites and radiation zone effects.
</p></details>