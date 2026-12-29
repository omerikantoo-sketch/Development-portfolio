[Back to the overview](../README.md)

# Project Meridian: planets at real size

Roblox positions lose accuracy a few kilometres from the centre of the map. Meridian keeps its own double-precision coordinates and moves the universe around the player, which allows worlds the size of Mars and a flight from the ground to orbit without a loading screen.

![Generated terrain under two suns, captured in Roblox Studio.](../assets/meridian/two-suns.jpg)

*Generated terrain under two suns, captured in Roblox Studio.*

## Terrain

A planet is a function of its seed, so nothing about its surface has to be stored. Climate comes from latitude, height and distance to the sea. Rivers are traced downhill until they reach a lake or the coast, then cut into the terrain.

| ![A banded planet seen from space.](../assets/meridian/gas-giant.jpg) | ![Snow-covered terrain with the sun low.](../assets/meridian/snow-terrain.jpg) |
| --- | --- |

## Ships you can walk around in while they fly

The ship stays still in the Roblox world and everything outside it moves. The crew can leave their seats during a jump because the floor under them never does.

## Multiplayer

The server decides money, cargo, damage, death and rewards. A client can only ask. NPC ships are flown by the server, so every player sees the same fight.

## Injury and treatment

Wounds sit on specific body parts and cost blood. Pulse, blood pressure and consciousness follow from the loss. Each treatment has limits: a bandage will not stop an artery, and nothing in the field stops internal bleeding.

## Ships and cities

The capital ships are walkable from the hangar to the bridge.

![Command bridge of a carrier](../assets/meridian/carrier-bridge.jpg)

*Command bridge of a carrier*

| ![The city planet Vesper from above.](../assets/meridian/vesper.jpg) | ![Armoury](../assets/meridian/armoury.jpg) |
| --- | --- |
| The city planet Vesper from above. | Armoury |
