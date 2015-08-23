There are three types of game modes in Ambulance Dash:

## Day Shift
You have a set amount of time (e.g. 3 minutes) to rescue all the patients on the map. 

### Balancing
When placing patients on the tilemap, their **frequency** should be set to 0. This means the patient spawns only once during the game.

In the TMX level, balance the amount of patients and the amount of fuel. Fuel can respawn if necessary. 3 minutes is a good length of time for a "session", so maybe bracket how many patients people can rescue in that time.

## Sudden Death
You start with a limited amount of time on the clock, and you can get more time by rescuing patients.

### Balancing
When placing patients on the tilemap, they should be placed liberally so that there are always patients available. Balance the **frequency** and **frequencyUpperRange** parameters so that new patients are always appearing on the map, but not in a deterministic order. 

The **severity** and **frequency/frequencyUpperRange** parameters could also be randomized when the TMX gets loaded, so that it's different every time!

## Endless
The clock counts up, and the patients just keep comin'.

See **Sudden Death** for guidelines on placing patients; this could actually be the same map, since there should also be an endless supply of patients for this mode. Especially if it's randomized on TMX load.