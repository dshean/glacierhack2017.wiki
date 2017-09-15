We utilized Google Earth Engine to map the thickness of debris on the Khumbu Glacier.

## Energy Balance Model
We calculated debris thickness using the energy balance model described by _[Rounce and McKinney (2014)](www.the-cryosphere.net/8/1317/2014/)_.

The steady state surface energy balance is:

![Steady state surface energy balance equation](https://github.com/dshean/glacierhack2017/blob/master/wiki_img/SteadyStateSurfaceEnergyBalance.JPG?raw=true)

where 
- **_R<sub>n</sub>_** is the net radiation flux, 
- **_LE_** is the latent heat flux, 
- **_H_** is the sensible heat flux, and 
- **_Q<sub>c</sub>_** is the ground heat flux. All variables are in W m<sup>-2</sup>.

We calculate the net radiation flux and sensible heat flux, assume latent heat flux is zero, and solve for ground heat flux.

The net radiation flux is:

![Net radiation flux equation](https://github.com/dshean/glacierhack2017/blob/master/wiki_img/NetRadiationFlux.JPG?raw=true)

where
- **_S&#129107;_** is the incoming shortwave radiation (W m<sup>-2</sup>),
- **_&#945;_** is the albedo (0.30),
- **_&#949;_** is the emissivity (0.95),
- **_L&#129107;_** is the incoming longwave radiation (W m<sup>-2</sup>),
- **_&#963;_** is the Stefan-Boltzmann constant (5.67 x 10<sup>-8</sup> W m<sup>-2</sup> K<sup>-4</sup>), and
- **_T<sub>S</sub>_** is the surface temperature (K).

The latent heat flux is:

![Latent heat flux equation](https://github.com/dshean/glacierhack2017/blob/master/wiki_img/LatentHeatFlux.JPG?raw=true)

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