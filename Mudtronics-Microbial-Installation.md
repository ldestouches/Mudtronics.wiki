On this page we show how we harnessed the Mi-Hy technology to take voltage readings of natural soil microbes over the course of a few days.

## Video of the setup:

[![Watch the video](https://img.youtube.com/vi/GtRxBHtJQXw/hqdefault.jpg)](https://youtu.be/GtRxBHtJQXw)

## Photos

<img src="https://raw.githubusercontent.com/ldestouches/Mudtronics/main/solid_soil_culture.jpeg" height="300">
<img src="https://raw.githubusercontent.com/ldestouches/Mudtronics/main/planted_electrodes.jpeg" height="300">
<img src="https://raw.githubusercontent.com/ldestouches/Mudtronics/main/lab.jpeg" height="300">

## Protocol
1. Soil is collected from the garden. 
2. Portion of the soil is autoclaved for sterilization.
3. Broth media and broth media with agar prepared in jars and autoclaved.
4. Plates poured and allowed to set before inoculation with sprinkles of soil.
5. LB liquid media inoculated with soil.
6. Plates and liquid cultures placed in incubator at 37 degrees celsius for 12 hours.
7. Cut strips of thin carbon felt mesh, thread with wire and wrap around ceramic pot. This will be the positive anode.
8. Thick carbon felt tightly wrapped inside ceramic pot and thread with wire. This will be the negative cathode.
9. Electrodes are dipped in autoclaved 1% agar to increase microbial attachement.
10. Electrodes are planted in autoclaved soil. Soil is pressed down to minimise oxygen flow.
11. Overnight liquid cultures are pipetted in the soil around the electrode.
12. In one condition, wires were planted directly into autoclaved soil to act as a control.
13. The electrodes are plugged into a Raspberry Pi that runs a python program that reads the voltage every 5 minutes and stores these values locally. Code can be found here: [voltagesToLocalFile.py](https://github.com/ldestouches/Mudtronics/blob/main/voltagesToLocalFile.py)
14. After 3 days, a second overnight culture is inoculated into the soil.

## Results

<img src="https://raw.githubusercontent.com/ldestouches/Mudtronics/main/soil_plot.png" width="700">

Results show a dip in voltage after inoculation. However, we also notice a dip in the control condition without microbial cultures.
These results are inconclusive and further work needs to made to optimize microbial culture voltage readings.

A similar experiment conducted in march with carbon felt electrodes but without a ceramic membrane had shown increase in voltages for cultures of _Shewanella oneidensis_ and _Lactoplantibacillus plantarum_ after inoculation. Arrows show inoculation events.

<img src="https://github.com/ldestouches/Mudtronics/blob/main/20260302_MicrobialMelodies.jpeg" width="700">

For next time, the Mudtronics installation could be made with the _Lactoplantibacillus_ and _Shewanella_ species to act as positive controls for this method. 


 



