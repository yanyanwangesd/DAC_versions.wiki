This is the necessary workflow to define a proper geometry and parameter space to start your model. The steps below are in addition to other considerations of your model, for example, the time step, output frequency, etc. The steps below are crucial for a relatively stable grid and avoid non-physical or numerical settings that violate DAC internal algorithms. 

**Step 1**, Decide physical properties: channel head length (**_Xc_**), erodibility (**_k_scalar1_**), hillslope diffusivity.

**Step 2**, Decide Hack's law-related params.

**Step 3**, Decide the numerical grid-related parameters, e.g. grid spacing, time step, add and remove node parameters,...Check individual wiki pages for constraints to consider when setting these parameters.

* Quick cheat sheet: 
  * _dx_ > _Xc_
  * _amin_ > ka*Xc^h
  * _lmax_ > _dx_ and _lmax_ > _2*Xc_
  * _ldivmax_ > _dx+Xc_

**Step 4**, Now you can decide Stream-power law related params (area exponent **_m_** only).

**Step 5**, Set up your variable model parameters, e.g. uplift, topography, precipitation, advection...