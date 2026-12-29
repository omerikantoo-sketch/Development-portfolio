[Back to the overview](../README.md)

# Site Halite

An SCP horror project set in a salt mine. The main mechanics are a blind NPC that reacts to noise, a second NPC that replays player movement, and a power and injury system.

## Medical system

Each injury is attached to a body part. Blood loss affects the player's vital signs, and different injuries need different treatments. Some items can be used in the field; others require an infirmary bed.

| ![The body chart during a blackout, with a bleeding leg.](../assets/site-halite/body-chart.jpg) | ![Infirmary beds with patient monitors.](../assets/site-halite/infirmary.jpg) |
| --- | --- |
| The body chart during a blackout, with a bleeding leg. | Infirmary beds with patient monitors. |

## The Sounder

I wanted the Sounder to feel like it was actually looking for you, rather than always knowing where you were. I experimented with having it guess which room a sound came from and search there. This means players can potentially distract it or give it the wrong idea.

Looking back, having it investigate the last sound and then search nearby rooms would probably be simpler. I haven't included performance tests for the original approach here.

## Power grid

The site has a working power system. If too much equipment is running on one circuit, a breaker can trip. Less important equipment loses power first.

![The breaker wall. The diagram above it shows the live network.](../assets/site-halite/breaker-wall.jpg)

*The breaker wall. The diagram above it shows the live network.*

## Movement replay

The Understudy can repeat a player's movements from the previous minute. I wanted players to occasionally see something moving the way they had just moved.

## Level design

The cavern and corridors are designed around the sound-based NPC and the site's blackout mechanic.

![The main cavern, with the flooded pit and the gallery above it.](../assets/site-halite/cavern.jpg)

*The main cavern, with the flooded pit and the gallery above it.*

| ![North corridor.](../assets/site-halite/north-corridor.jpg) | ![The same corridor in a blackout.](../assets/site-halite/north-corridor-blackout.jpg) |
| --- | --- |
| North corridor. | The same corridor in a blackout. |

![Pipes and valves on the far side of the cavern.](../assets/site-halite/pipes-and-valves.jpg)

*Pipes and valves on the far side of the cavern.*

The models of the Understudy and the Sounder are under [3D modelling](modelling.md).
