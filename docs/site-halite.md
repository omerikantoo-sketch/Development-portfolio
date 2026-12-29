[Back to the overview](../README.md)

# Site Halite

Site Halite is a containment site in an old salt mine. Two anomalies live there: the Sounder, which is blind and hunts by sound, and the Understudy, which replays the last minute of your movement.

## Medical system

The body has blood volume, red cells, pressure, pulse and oxygen. A wound bleeds by the pressure behind it, and the pulse climbs before the pressure falls. A tourniquet, bandage, chest seal or splint can be used on the spot. Stitches, saline, blood and oxygen need a bed in the infirmary.

| ![The body chart during a blackout, with a bleeding leg.](../assets/site-halite/body-chart.jpg) | ![Infirmary beds with patient monitors.](../assets/site-halite/infirmary.jpg) |
| --- | --- |
| The body chart during a blackout, with a bleeding leg. | Infirmary beds with patient monitors. |

## The Sounder

The Sounder never reads player positions. It keeps a probability for every room and updates it with Bayes’ rule from what it hears. In 3,000 simulated trials it named the right room for a running player 80% of the time, against 44% for simply going to the last doorway.

## Power grid

The site’s electricity works like in real life. Breakers heat up and trip, a trip can overload the next line, and the least important loads are cut first.

![The breaker wall. The diagram above it shows the live network.](../assets/site-halite/breaker-wall.jpg)

*The breaker wall. The diagram above it shows the live network.*

## Movement replay

The Understudy’s tape stores one minute of movement in 7,200 bytes and plays it back within 0.05 studs of the original path.

## Level design

Everything unusual in the building is there because the Sounder hunts by sound.

![The main cavern, with the flooded pit and the gallery above it.](../assets/site-halite/cavern.jpg)

*The main cavern, with the flooded pit and the gallery above it.*

| ![North corridor.](../assets/site-halite/north-corridor.jpg) | ![The same corridor in a blackout.](../assets/site-halite/north-corridor-blackout.jpg) |
| --- | --- |
| North corridor. | The same corridor in a blackout. |

![Pipes and valves on the far side of the cavern.](../assets/site-halite/pipes-and-valves.jpg)

*Pipes and valves on the far side of the cavern.*

The models of the Understudy and the Sounder are under [3D modelling](modelling.md).
