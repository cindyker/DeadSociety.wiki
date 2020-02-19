## Set spawnpoints
To set a spawn point, you perform: `/deadsociety setSpawnPoint` and to set an existing spawn point to a new one by performing: `/deadsociety setSpawnPoint <spawnPoint>`.

## How to spawn randomly
To randomspawn, you can perform: `/randomSpawn | /RSpawn`. Only players with a permission can always perform this command.

## How to use signs
The only thing you have to do is to apply the first line as `[RandomSpawn]`to be randomly teleported in the current world. If you want the players to be teleported on a different world, you can always apply the second line with the world name.

## Override Bed Spawn points on Death
Player respawn location will be overridden on death to the respawn location of one of the random spawn points
used for the Random Spawn command. This will override Vanilla Bed Spawn Location.
Set this config option to true:
```yaml
use-random-respawn-locations-on-death: false
```