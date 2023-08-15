Unstable divide solutions make the river network unstable, especially at channel head nodes. The movie attached shows the flickering rivers and unstable erosion rate at the channel head area. The movie is a simple block uplift model with a homogenous uplift rate of 0.22 mm/yr. At steady state, the erosion rate everywhere should balance the imposed uplift rate. But with flickering issues, this model never reaches a steady state and the unbalanced erosion rate at channel head nodes recurs. The input DAC file to produce this flickering landscape is attached [here](https://github.com/yanyanwangesd/DAC_versions/files/12342880/init.txt).

The divide, including its position and height, is solved from the two bounding channel heads. At a simple ss state where erosion balances uplift, erosion rate of channel heads is predictable from uplift rate (U), rock erodibility of fluvial incision (K), hillslope diffusivity (Kf), critical channel head length (Xc), and threshold angle hillslope diffusion (theta). Flickering is prone to happen when Xc is small, for example, below 1500 m. The flickering is not physical and should be fixed if a model has flickering. The parameters mentioned above can be adjusted to suppress the flickering. Tricks are:
* change U/K ratios
* increase theta, this works well for small Xc
* increase Xc
* decrease Kf

To be continued...




https://github.com/yanyanwangesd/DAC_versions/assets/108676831/377c2953-bafa-46bf-abd6-d1e80fb545f4