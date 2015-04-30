There are three types of game modes in Ambulance Dash:

## Day Shift
You have a set amount of time (e.g. 3 minutes) to rescue all the patients on the map. 

When placing patients on the tilemap, their **frequency** should be set to 0. This means the patient spawns only once during the game.

## Sudden Death
You start with a limited amount of time on the clock, and you can get more time by rescuing patients.

When placing patients on the tilemap, they should be placed liberally so that there are always patients available. A spawner will be created for every patient object on the map; this spawner will only spawn a new patient if the previous one has been picked up. With this in mind, balance the **frequency** and **frequencyUpperRange** parameters so that new patients are always appearing on the map, but not in a deterministic order.

## Endless
The clock counts up, and the patients just keep comin'.

See **Sudden Death** for guidelines on placing patients; this could actually be the same map, since there should also be an endless supply of patients for this mode.