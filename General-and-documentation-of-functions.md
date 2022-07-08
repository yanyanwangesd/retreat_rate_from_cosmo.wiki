# **0 General**
This program is developed for your research paper: _Wang Y. and Willett S.: Escarpment retreat rates derived from detrital cosmogenic nuclide concentrations, Earth Surf. Dynam. Discuss. [preprint], [https://doi.org/10.5194/esurf-2021-27](url) , in review, 2021._

This program is MATLAB based. To use this program, you need all the .m files in the master-branch. Additional topographic analysis toolbox of TopoToolBox is used. You may download the toolbox from its webiste: _[https://topotoolbox.wordpress.com/download/](url)_.

Coordinate transformation functions are also required to use this program. These functions are included in the master-branch. Respective licences are found in the master-branch.


# **1 Major functions/scripts**

**_Retreat_rate_from_10Be_single_basin.m_**  is the major script to calculate directional mass flux (e.g. conventional erosion rate, purely horizontal retreat rate) from cosmogenic 10Be concentration of a basin.

**_radial_plot_retreat_rate.m_**  is a script to plot a radial plot which shows the retreat direction and the respective retreat rate from the out .mat file of **_Retreat_rate_from_10Be_single_basin.m_**. Please refer to Figure 9 in our paper as an example figure.

**_River_segment_orientation.m_** is a script to manually choose the two ends of a river segment(s), and calculate the orientation of the segment. This script can be used to determine the orientations of characteristic escarpment-draining rivers. It uses the function **_vector_orientation.m_**.

# **2 Supporting functions**

**_CNP.m_** is a function that calculates the cosmogenic nuclide production rate the earth surface for a basin DEM. This function is group work fo the ESD ETH (Earth Surface Dynamics). The algorithm is first put together and applied in paper: _Lupker, M., Blard, P. H., Lavé, J., France-Lanord, C., Leanni, L., Puchol, N., ... & Bourlès, D. (2012). 10Be-derived Himalayan denudation rates and sediment budgets in the Ganga basin. Earth and Planetary Science Letters, 333, 146-156. doi: [https://doi.org/10.1016/j.epsl.2012.04.020](url)_.

**_DEM_3D_triangle_surfaces.m_**  is a function to calculate the norms of elemental triangular surfaces of a basin DEM. This is necessary for implement the Local Scalar Product method in our paper.

**_truncnormrnd.m_**  is a function of truncated normal deviate generator. The license file is to be added. See [https://groups.google.com/forum/#!topic/comp.soft-sys.matlab/_WXo4FhVP4g](url)

**_vector_orientation.m_**  is a function to calculate the orientation of a 2D vector. It is used to determine the geogprahic orientations of characteristic rivers of a basin.
