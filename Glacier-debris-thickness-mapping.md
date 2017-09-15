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
- **_&#963;_** is the Stefan-Boltzmann constant (5.67 x 10<sup>-8</sup> W m<sup>-2</sup>K<sup>-4</sup>), and
- **_T<sub>S</sub>_** is the surface temperature (K).