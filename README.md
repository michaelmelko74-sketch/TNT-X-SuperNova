# Supernova

A Fabric mod for Minecraft 1.21.11. Light the TNT-X and a star is born, dies, explodes and leaves a black hole that slowly eats the world.

> **This permanently wrecks the world you use it in.** Use a new world, or make a backup first.

## Install

1. Install Fabric Loader (0.20.1 or newer) for Minecraft 1.21.11.
2. Put **Fabric API** for 1.21.11 and `supernova-2.0.1.jar` in your `mods` folder.
3. Start the game with the Fabric profile.

On a server, the server and every player need the mod.

## How it goes

| When | What happens |
| --- | --- |
| New world | You start in a village, if there is one within a few thousand blocks. Every village has a **lab** with a TNT-X in a glass case, a **siren tower**, and up to two **bunkers** |
| Light the TNT-X | A star forms and climbs into the sky. Shelters and outposts appear |
| About 40 seconds later | The star swells, turns red, collapses and goes **supernova** |
| The shockwave hits | In a shelter or bunker, or deep underground, you are safe. Outside, you **black out and wake up as a ghoul** |
| After the blast | A black hole eats the land, about one block every two seconds and slowly faster |
| Super Stopper | Stops the black hole. The land stays a wasteland |

Villages in worlds you already have get their lab, siren tower and bunkers too, the next time you go near them. Only the starting point is for new worlds.

### Ghouls

Your skin turns rotten, your armour is ruined (5 to 15% left), and these change at random: health, speed, strength, tough skin, jumping, digging and size. Some come out better, some worse. It lasts until you die.

## After the blast

- **Bad air.** Outside, the smog burns your lungs. The lungs next to your hotbar turn black from the bottom up, and when they are empty you take damage. A **gas mask** stops it (it wears out, repair it with charcoal in an anvil). A roof keeps smog out, shelters and bunkers keep everything out. A water bottle soothes your lungs.
- **Siren towers** talk to you when you are within about 230 blocks. First they tell you not to panic. When the black hole is gone they bring news about the economy and the rebuilding.
- **Raiders, wild ghouls and ghoul raiders** roam the wasteland. Some villagers caught by the blast turn into them.
- **Citizens.** In some shelters you find two people with beans and water. Right click one: once a day they share some.
- **Supply jets** drop a crate near you or near a siren tower every few minutes. Look for the red smoke and right click the crate.
- **Bombers** come too, and about one raid in four is a **nuke**: get into a shelter. The air around the crater stays poisonous for ten minutes. Shelters are not damaged.
- **Rebuilding** takes five Minecraft days after the black hole is gone. The war ends at 75 percent and the air is clean at 90 percent. The land itself stays a wasteland.

## Guns

Right click shoots, hold it to keep shooting. Sneak and right click reloads, an empty gun reloads by itself.

| Gun | Rounds | Ammunition |
| --- | --- | --- |
| Pistol | 12 | Bullets |
| Shotgun | 6 | Shotgun shells |
| Rifle | 24 | Bullets |

You find them in outposts and supply crates and on dead raiders, or craft them.

## Recipes

```
TNT-X                 Super Stopper
B T B                 O D O
T G T                 D D D
B T B                 O D O
B = blaze powder      O = obsidian
T = TNT               D = diamond
G = glowstone
```

```
Gas mask      Pistol      Shotgun     Rifle       Siren
L L L         I I I       I I R       I I R       C C C
G H G         . R I       W W I       W I W       C N C
L I L                                 . I .       I R I
L = leather   G = glass   H = charcoal   I = iron ingot
R = redstone  W = planks  C = copper ingot   N = note block

In any order:
16 bullets         copper ingot, gunpowder, iron nugget
8 shotgun shells   paper, gunpowder, iron nugget
3 water bottles    water bucket, charcoal, 3 glass bottles
2 cans of beans    2 iron nuggets, 2 cocoa beans
```

Light the TNT-X with flint and steel or redstone. Place the Super Stopper within 96 blocks of the edge of the hole. It starts by itself and needs 12 seconds. If it did not start, right click it.

## Distance meter

Shows how far away the edge is, when it reaches you, and arrows to the nearest shelter and outpost. **K** hides or shows it.

## Commands (cheats on)

| Command | Does |
| --- | --- |
| `/supernova start` | Starts a star where you stand |
| `/supernova skip` | Jumps to the next part |
| `/supernova speed 10` | Makes the hole eat 10 times faster (0 to 50) |
| `/supernova stop` | Collapses the black hole |
| `/supernova clear` | Removes everything from the sky, the land stays as it is |
| `/supernova ghoul` / `human` | Turns you into a ghoul or back |
| `/supernova supply` / `raid` / `nuke` | Calls supply jets, bombers or a nuke |
| `/supernova gang` | Raiders or ghouls come for you |
| `/supernova news` | The siren towers say something |
| `/supernova rebuild 50` | Sets the rebuilding to 50 percent |
| `/supernova war off` / `on` | Stops or allows bombers and nukes |
| `/supernova status` | Shows what is going on |

## Building it yourself

Gradle needs Java 25 to run, the mod itself targets Java 21. Run `gradlew build`; the jar ends up in `build/libs`.
