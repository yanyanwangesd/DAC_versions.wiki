The _init.dac_ file is a text file that will be read by the subroutine of _floader.f90_. In this _init.dac_ file, there are multiple aspects of a DAC model that should be prescribed by the user. Some general comments about the _init.dac_ file can be found in the _init.dac_ itself. Here I will briefly explain some of the very important parameters in _init.dac_ file.  (not finished documenting yet)

## Stream-power model e = K*(A^m)*(S^n)

Currently, DAC only solve for **_n=1_**.

**_m_** in theory can be any number between 0~1.

## Hack's law A = Ka*x^h

There is no constrain of **_Ka_** and **_h_**, it can be any positive value that might be found in natural rivers. Please refer to [_Liran et al., 2014_](https://onlinelibrary.wiley.com/doi/full/10.1002/esp.3514) for a proper value specification of **_Ka_** and **_h_**. 

## Channel head length Xc
Is very important, inappropriate Xc leads to fatal errors!
* (1) Channel head length is a physical property that characterizes the absolute dominance of fluvial incision over other erosional process (e.g. diffusional). 

The parameter **_Xc_** defines how close the channel head is to the water divide. In nature, this distance is usually longer than 1500m (ref needs filled). So to respect the physics, the **_Xc_** should generally bigger than 1500m.

* (2) But the **_Xc_** should also respect the grid size, it should be smaller than the grid spacing. If **_Xc_** is larger than the grid spacing, the river network and major divide position may not reflect the uplift pattern at steady state.

* (3) The Xc should respect the grid size in another level that improper Xc/dx would lead to river routing/ add and remove node problem on the front and back boundary. An problematic example setting is attached here [init.dac](uploads/8b6885ec155a9f913ce0925005cad7aa/init.dac) The bug needs to be fixed. 
If change m=0.5 to m=0.49, this problem disappears for the same setting. 

## lmax, the maximum distance between two nodes before adding new node
This parameter is given by **_lmax_**. This parameter characterises the distance between two existing connected river nodes. 

(1) **_lmax_** should be larger than the original grid spacing (at Time 0). 

(2) Half of the **_lmax_** should be bigger than the channel head length **_Xc_**. This is because in the _add_and_remove_nodes_2.f90_, the location of new node equal to 50% of the max length between nodes (plus some random perturbation). If **_lmax_**/2 is smaller than **_Xc_**, it will be removed anyway in the routine check of **_amin_**, so if set **_lmax_**/2 smaller than **_Xc_**, it only adds non-necessary computation.

