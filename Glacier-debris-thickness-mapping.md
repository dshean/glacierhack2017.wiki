# The Problem
Glaciers in High Mountain Asia are losing mass rapidly. Approximately 15-30% of these glaciers, depending on the region, are debris-covered. Previous studies have predicted that by 2100 glaciers in the Everest Region could lose upwards of 95% of their volume (Shea et al., 2015) or as low as 10% (Rowan et al., 2015). In order to improve these projections, accurate estimates of debris thickness are required.

# Our Goal
Develop an automated open-source method for deriving debris thickness maps for glaciers in High Mountain Asia by leveraging the tools and expertise of the geohackweek.

# Existing Methods
Debris thickness can be estimated using a debris-covered glacier energy balance model in conjunction with thermal satellite imagery (e.g., Landsat or ASTER) or with geodetic mass balance estimates. The geodetic approach is able to estimate thick debris (> 0.5 m) over stagnant debris-covered glaciers, but performs poorly over active portions of the glacier. The thermal approach on the other hand is not influenced by glacier dynamics, but can only estimate thinner debris (< 0.5 m). Hence, a combination of these two approaches could yield the first accurate estimates of debris thickness over debris-covered glaciers. We chose to focus only on the thermal approach as it is faster, and the imagery is widely available.

# DebrisHack
We used Google Earth Engine to map the surface temperature and thickness of debris on the Khumbu Glacier.

## Surface Temperature
David Rounce wrote a surface temperature calculation script in Google Earth Engine. The script is available [here](https://code.earthengine.google.com/20a3afab4883d70ab5f7e2daa556b102) (note: static script generated 2017/09/15 14:36 PDT). The goal was to combine the surface temperature with meteorological data in an energy balance model to estimate debris thickness.  We quickly realized that this goal would be difficult to accomplish in only a couple of days, so we broke it down into parts to make progress.

Surface temperature was estimated from the thermal infrared band (Band 10) from Landsat 8.  This was done for 26 images from 2014 - 2016 between May 15 - October 15.  The first lesson we learned was that any raster math on image collections requires a function or an expression.  We used .map functions to convert the thermal band to Surface temperature.  A cloud mask was then applied to identify reliable pixels.

A few obstacles that still need to be tackled:
- Use the acquisition date to select the correct meteorological data
- Develop an algorithm to identify the least cloudy image over the glacier itself
- Try to use the Python API to avoid the "bulky" raster math associated with java script over image collections

## Debris Thickness
Taryn Black wrote a debris thickness calculation script in Google Earth Engine. The script is available [here](https://code.earthengine.google.com/f4c85a07b3854391204061a7b9a6aad7) (note: static script generated 2017/09/15 13:56 PDT).

### Data

We imported the National Centers for Environmental Prediction (NCEP) Climate Forecast System (CFS) 6-hourly products, directly available through Google Earth Engine (ImageCollection ID: `NOAA/CFSV2/FOR6H`), to run our energy balance model. We use the following bands in our model:

- `Downward_Short-Wave_Radiation_Flux_surface_6_Hour_Average` (band 1),
- `Downward_Long-Wave_Radp_Flux_surface_6_Hour_Average` (band 0),
- `Pressure_surface` (band 10),
- `u-component_of_wind_height_above_ground` (band 14),
- `v-component_of_wind_height_above_ground` (band 17), and
- `Temperature_height_above_ground` (band 13)

### Energy Balance Model
We calculated debris thickness using the energy balance model described by _[Rounce and McKinney (2014)](www.the-cryosphere.net/8/1317/2014/)_. 

The steady state surface energy balance is:

![Steady state surface energy balance equation](https://github.com/dshean/glacierhack2017/blob/master/wiki_img/SteadyStateSurfaceEnergyBalance.JPG?raw=true)

where 
- **_R<sub>n</sub>_** is the net radiation flux, 
- **_LE_** is the latent heat flux, 
- **_H_** is the sensible heat flux, and 
- **_Q<sub>c</sub>_** is the ground heat flux. All variables are in W m<sup>-2</sup>.

We calculate the net radiation flux and sensible heat flux, assume latent heat flux is zero, and solve for ground heat flux.

#### Net radiation flux

The net radiation flux is:

![Net radiation flux equation](https://github.com/dshean/glacierhack2017/blob/master/wiki_img/NetRadiationFlux.JPG?raw=true)

where
- **_S&#129107;_** is the incoming shortwave radiation (W m<sup>-2</sup>),
- **_&#945;_** is the albedo (0.30),
- **_&#949;_** is the emissivity (0.95),
- **_L&#129107;_** is the incoming longwave radiation (W m<sup>-2</sup>),
- **_&#963;_** is the Stefan-Boltzmann constant (5.67 x 10<sup>-8</sup> W m<sup>-2</sup> K<sup>-4</sup>), and
- **_T<sub>S</sub>_** is the surface temperature (K).

Our function `net_radiation_flux` calculates the net radiation flux using NCEP data for _S&#129107;_ and _L&#129107;_, the defined constants for _&#945;_, _&#949;_, and _&#963;_, and an estimated _T<sub>S</sub>_ of 280 K. In the future we would like to use a calculated _T<sub>S</sub>_ from David's model.

#### Sensible heat flux

The sensible heat flux is:

![Sensible heat flux equation](https://github.com/dshean/glacierhack2017/blob/master/wiki_img/SensibleHeatFlux.JPG?raw=true)

where
- **_&#961;<sub>air</sub>_** is the density of air (1.29 kg m<sup>-3</sup>),
- **_P_** is the atmospheric pressure (Pa),
- **_P<sub>0</sub>_** is the atmospheric pressure at sea level (101,325 Pa),
- **_c_** is the specific heat capacity of air (1010 J kg<sup>-1</sup> K<sup>-1</sup>),
- **_u_** is the wind speed (m s<sup>-1</sup>),
- **_T<sub>air</sub>_** is the air temperature 2 m above the surface (K),
- **_T<sub>s</sub>_** is the surface temperature (K), and
- **_A_** is the dimensionless transfer coefficient, which is defined as:

![Transfer coefficient](https://github.com/dshean/glacierhack2017/blob/master/wiki_img/TransferCoefficient.JPG?raw=true)

where
- **_k<sub>vk</sub>_** is von Karman's constant (0.41),
- **_z_** is the height of meteorological measurements (2 m), and
- **_z<sub>0</sub>_** is the surface roughness length, assumed to be 0.016 m.

Our function `sensible_heat_flux` calculates the sensible heat flux using NCEP data for _P_, _u_, and _T<sub>air</sub>, the defined constants for _&#961;<sub>air</sub>_, _P<sub>0</sub>_, and _c_, an estimated _T<sub>S</sub>_, and _A_ calculated from our function `transfer_coeff` which uses the defined constants _k<sub>vk</sub>_, _z_, and _z<sub>0</sub>_.

#### Debris thickness

To calculate debris thickness, we invert the nonlinear model for ground heat flux:

![Nonlinear ground heat flux equation](https://github.com/dshean/glacierhack2017/blob/master/wiki_img/NonlinearGroundHeatFlux.JPG?raw=true)

where

- **_Q<sub>c</sub>_** is the ground heat flux,
- **_G<sub>ratio</sub>_** is the nonlinear approximation factor (2.7),
- **_k<sub>eff</sub>_** is the effective thermal conductivity (0.96 W m<sup>-1</sup> K<sup>-1</sup>),
- **_T<sub>S</sub>_** is the surface temperature (K), and
- **_d_** is the debris thickness (m).

We plug this equation, the net radiation flux, and the sensible heat flux into the surface energy balance equation and invert to solve for debris thickness.

Our function `debris_thickness` calculates debris thickness _d_ using the calculated net radiation flux and sensible heat flux, the defined constants for _G<sub>ratio</sub>_ and _k<sub>eff</sub>_, and an estimated _T<sub>S</sub>_.

## A work in progress...
Currently, the script calculates 'debris thickness' for the entire globe. The imagery needs to be filtered down to just the area of the Khumbu Glacier. This should be easy to implement - I just need a polygon to outline the glacier.

We would like to use the output of the surface temperature script in the energy balance model, instead of assuming a constant surface temperature. This will require correlating the dates of Landsat imagery used to calculate surface temperature with the dates of NCEP imagery used in the energy balance model. This filtering problem will not be as easy to implement.

The NCEP imagery is too low-resolution to map thickness variations across the Khumbu Glacier. Gotta find higher-res climate data!