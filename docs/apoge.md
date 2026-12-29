[Back to the overview](../README.md)

# APOGE

The staff of APOGE follow a working day. They leave home, travel to work, do the job, eat lunch and go back. The server runs all of it, and players walk into the middle of it.

| ![A guard stops a car at the main gate and asks for ID.](../assets/apoge/main-gate.jpg) | ![Roads, crossings and bus stops used by NPC drivers and walkers.](../assets/apoge/roads.jpg) |
| --- | --- |
| A guard stops a car at the main gate and asks for ID. | Roads, crossings and bus stops used by NPC drivers and walkers. |

## NPC drivers

NPCs drive the same physical cars as players, with raycast suspension and tyre grip. They find a route on a lane graph, steer by pure pursuit, reserve a junction before they enter it, and stop for people on crossings.

## Staff shuttle

Two buses run the loop in opposite directions. Before leaving, each commuter compares walking with the bus, using live arrival times, and waits indoors until it is time to go to the stop. They queue in order, board, ride and get off.

## Main gate and security

Guards check passes on foot and through the driver’s window, and they remember people they have met. If somebody runs the gate, the response goes up in steps: a shout, a last warning, a drawn weapon, and only then a shot. Standing still at any point ends the escalation. Guards hold fire when anyone else is in the way.

## Level design

APOGE is one connected place of about 4,400 by 2,600 studs, with a containment level below it. It is laid out like a working installation: visitors come in by one road, stop at one gate, and go down to containment by lift from the headquarters.

![The approach road at golden hour.](../assets/apoge/approach-road.jpg)

*The approach road at golden hour.*

Players spend a lot of time finding their way, so each area has its own look. Corridors change from plaster and walnut near the entrance to painted block with coloured stripes, then to raw concrete in heavy containment. You can tell how deep you are without reading a sign.

![Light containment. Yellow marks the containment doors, and blue signs name the rooms.](../assets/apoge/light-containment.jpg)

*Light containment. Yellow marks the containment doors, and blue signs name the rooms.*

| ![The staff dining hall in the Commons building.](../assets/apoge/dining-hall.jpg) | ![The first warning on the approach road.](../assets/apoge/warning-sign.jpg) |
| --- | --- |
| The staff dining hall in the Commons building. | The first warning on the approach road. |
