Unstable divide solutions make the river network unstable, especially at channel head nodes. A node may flip back and forth between two different receivers when the divide solution is unstable. The movie attached shows the flickering rivers and unstable erosion rate at the channel head area. The movie is a simple block uplift model with a homogenous uplift rate of 0.22 mm/yr. At a steady state, the erosion rate everywhere should balance the imposed uplift rate. But with flickering issues, the unbalanced erosion rate at channel head nodes recurs (blue and red colored area). The input DAC file to produce this flickering landscape is attached [here](https://github.com/yanyanwangesd/DAC_versions/files/12342880/init.txt).

The flickering is not physical and should be fixed if a model has flickering. The divide, including its position and height, is solved from the two bounding channel heads. At a simple steady state where erosion balances uplift, erosion rate of channel heads is predictable from uplift rate (U), rock erodibility of fluvial incision (K), hillslope diffusivity (Kf), critical channel head length (Xc), and threshold slope of hillslope diffusion (theta). Flickering is prone to happen when Xc is small, for example, below 1500 m. The parameters mentioned above can be adjusted to suppress the flickering. 

There are some quantitative relationships to be met to suppress the flickering. Hack's law parameters in DAC are Ka and h which are used to specify channel head area where Ac = Ka*Xc^h. Consider steady state that erosion balances uplift rate, channel head slope S1 = (U/K/Xc^hm/Ka^m)^(1/n). Max diffusive slope of channel head S2 = U*Xc/Kf. To suppress flickering, the following must be met:
* S1<theta
* S1<S2
* theta-S1 is greater than some critical values. This critical value seems to be dependent on theta and Kf. Some combinations of theta and S1 are: (1) theta (21 degree), S1 (7.8 degree) (2) theta (35 degree), S1 (13.4 degree) (3)...
* S1 is smaller than 10 degree (?, from parameter test experience) 

To meet the relations above, tricks are:
* change U/K ratios
* increase theta, this works well for small Xc
* increase Xc
* decrease Kf

https://github.com/yanyanwangesd/DAC_versions/assets/108676831/61a56b20-3b24-4e9a-b134-cbc760df7e40



