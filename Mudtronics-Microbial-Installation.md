On this page we show how we harnessed the Mi-Hy technology to take voltage readings of natural soil microbes over the course of a few days.

## The Setup

[![Watch the video](https://img.youtube.com/vi/GtRxBHtJQXw/hqdefault.jpg)](https://youtu.be/GtRxBHtJQXw)

## Photos

<img src="https://raw.githubusercontent.com/ldestouches/Mudtronics/main/solid_soil_culture.jpeg" height="300">
<img src="https://raw.githubusercontent.com/ldestouches/Mudtronics/main/planted_electrodes.jpeg" height="300">
<img src="https://raw.githubusercontent.com/ldestouches/Mudtronics/main/lab.jpeg" height="300">

## Protocol
1. Soil was collected from the garden. 
2. Portion of the soil was autoclaved for sterilization.
3. Broth media and broth media with agar were prepared in bottles and autoclaved.
4. Plates were poured and allowed to set before inoculation with sprinkles of soil.
5. LB liquid media was inoculated with soil.
6. Plates and liquid cultures were placed in incubator at 37 degrees celsius for 12 hours.
7. Strips of thin carbon felt mesh were cut, threaded with wire and wrapped around the ceramic membrane pot. This will be the positive anode.
8. Thick carbon felt was tightly wrapped inside the ceramic pot and threaded with wire. This will be the negative cathode.
9. Electrodes were dipped in autoclaved 1% agar to increase microbial attachment.
10. Electrodes were planted in autoclaved soil. Soil was pressed down to minimize oxygen flow.
11. Overnight liquid cultures were pipetted into the soil around the electrode.
12. In one condition, wires were planted directly into autoclaved soil to act as a negative control for voltage readings.
13. The electrodes were plugged into a Raspberry Pi that runs a python program that reads the voltage every 5 minutes and stores these values locally. Code can be found here: [voltagesToLocalFile.py](https://github.com/ldestouches/Mudtronics/blob/main/voltagesToLocalFile.py)
14. After 3 days, a second overnight culture was inoculated into the soil.

## Results

<img src="https://raw.githubusercontent.com/ldestouches/Mudtronics/main/soil_plot.png" width="700">

Results show a dip in voltage after inoculation. However, we also notice a dip in the control condition without microbial cultures.
These results are inconclusive and further work needs to made to optimize microbial culture voltage readings.

A similar experiment conducted in march with carbon felt electrodes but without a ceramic membrane had shown increase in voltages for cultures of _Shewanella oneidensis_ and _Lactoplantibacillus plantarum_ after inoculation. Arrows show inoculation events.

<img src="https://github.com/ldestouches/Mudtronics/blob/main/20260302_MicrobialMelodies.jpeg" width="700">

For next time, the Mudtronics installation could be made with the _Lactoplantibacillus_ and _Shewanella_ species to act as positive controls for this method. 


 



