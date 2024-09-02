The _init.dac_ file is a text file that will be read by the subroutine of _floader.f90_. In this _init.dac_ file, there are multiple aspects of a DAC model that should be prescribed by the user. Some general comments about the _init.dac_ file can be found in the _init.dac_ itself. Here I will briefly explain some of the very important parameters in _init.dac_ file.  (not finished documenting yet)

## Stream-power model e = K*(A^m)*(S^n)

Currently, DAC only solves for **_n=1_**.

**_m_**, in theory, can be any number between 0~1.

## Hack's law A = Ka*x^h

There is no constrain of **_Ka_** and **_h_**, it can be any positive value that might be found in natural rivers. Please refer to [_Liran et al., 2014_](https://onlinelibrary.wiley.com/doi/full/10.1002/esp.3514) for a proper value specification of **_Ka_** and **_h_**. 

## Channel head length Xc
Is very important, inappropriate Xc leads to fatal errors!
* (1) Channel head length is a physical property that characterizes the absolute dominance of fluvial incision over other erosional processes (e.g. diffusional). 

The parameter **_Xc_** defines how close the channel head is to the water divide. In nature, this distance is usually longer than 1500m (ref needs filled). So to respect the physics, the **_Xc_** should generally be bigger than 1500m.

* (2) But the **_Xc_** should also respect the grid size, it should be smaller than the grid spacing. If **_Xc_** is larger than the grid spacing, the river network and major divide position may not reflect the uplift pattern at steady state.

* (3) The Xc should respect the grid size in another level that improper Xc/dx would lead to river routing/ add and remove node problem on the front and back boundary. A problematic example setting is attached here [init.dac](uploads/8b6885ec155a9f913ce0925005cad7aa/init.dac) The bug needs to be fixed. 
If change m=0.5 to m=0.49, this problem disappears for the same setting. 

* (4) Small Xc may lead to flickering at steady state. The flickering problem is documented [here](https://github.com/yanyanwangesd/DAC_versions/wiki/Unstable-divide-solution-and-flickering).

## lmax, the maximum distance between two nodes that connect with each other before adding a new node
This parameter is given by **_lmax_**. This parameter characterizes the distance between two existing connected river nodes. 

(1) **_lmax_** should be larger than the original grid spacing (at Time 0). 

(2) Half of the **_lmax_** should be bigger than the channel head length **_Xc_**. This is because in the _add_and_remove_nodes_2.f90_, the location of new node equal to 50% of the max length between nodes (plus some random perturbation). If **_lmax_**/2 is smaller than **_Xc_**, it will be removed anyway in the routine check of **_amin_**, so if set **_lmax_**/2 smaller than **_Xc_**, it only adds non-necessary computation.

## max_adv, maximum advection velocity. 
This parameter specifies when a node should be removed when it is too close to the boundary nodes. In the subroutine _add_and_remove_nodes_, an internal node is removed from the model when its distance between the nearest boundary is smaller than the product between max_adv and one timestep. Users should set this value to be 'big enough' based on their simulations when the model has horizontal velocity components (i.e. advection). max_adv should be bigger than the maximum horizontal velocity in the simulation. 



## Transient divides
Transient divides are solved from running average erosion rate of bounding nodes. DAC stores the running average erosion rates of each node if transient divide is used. Three variables characterise the running average of erosion rates: **_number of bins_** and **_number of samples per bin_**, and the timestep ***_dt_*. This running average algorithm will possibly introduce some numerical errors. So when running comparison models, better hold these three parameters fixed among different simulations if time-window size is guaranteed. 


* _**number of bins**_, this defines how many running average erosion rates are stored for each node. For example, if number of bins is 12, then maximum 12 running average erosion rates will be stored for each node. 
* _**number of sample per bin**_, this number is the number of samples per bin to calculate the mean erosion rate of this bin. Each sample erosion rate comes from one time step. 

When calculating for divide and captures, the running average of erosion rate is decides as follows: first of all, calculate the tau (response time) between the two bounding nodes i and j. Then find how much time steps fall into the tau. The mean erosion rate of these time steps are then calculated from averaging the erosion rates which is stored in the manner of binned mean erosion rates in the array of **_erosion_rate_history_**. 

Tau is calculated from Tau = (Lij^(1-hm)-Xc^(1-hm) )/(K*(P*Ka)^m)/(1-hm) where Lij is the Euclidian distance between the bounding node i and j. So when setting these two parameters above, first of all estimate the Tau, then according to the Tau and time stepping to decide how many erosion rate should contribute to the running average of erosion rate.

**_!! Important Constraints !!_**: the product of **_number of bins_** , **_number of samples per bin_** and the time stepping **_dt_** should be slightly larger than Tau. One can use the input parameter **_ldivmax_** as a  minimum estimate of Tau. 

The running average erosion rate is stored in the **_geometry%erosion_rate_history(number of nodes, number of bins)_**. It is updated in the subroutine **captures_and_divides.f90**.

If restart function is used, the **_geometry%erosion_rate_history_** is also read to insitialize the geometry. 