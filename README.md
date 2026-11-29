# Mycelium-Test
for back up + data storage (incomplete)

## Time|Voltage|Current Chart

raw V-I data from the Arduino measurements

<p align="center">
  <img src="img12345.png" alt="aa" width="15%">
</p>

at V = 0, the current remains

## My Imagination

<p align="center">
  <img src="Mycelium Visuals-1.jpg" alt="aa" width="75%">
</p>

<p align="center">
  <img src="Mycelium Visuals-2.jpg" alt="aa" width="75%">
</p>

<p align="center">
  <img src="my imagination.jpg" alt="aa" width="75%">
</p>


## Resistance Graph
<p align="center">
  <img src="resistanceDistributionByTime.png" alt="aa" width="75%">
</p>

- Environment: Java (Custom data parsing & visualization PDF)
- Data Processing: processed the raw V-I data in Java. No 2.0-second resistance cycle, but current kept flowing at 0 V
- Unresolved: I could not tell whether the current at 0 V came from charge stored inside the network (capacitive behavior), or inertia-like lag, or a delay in how the Arduino read voltage and current
