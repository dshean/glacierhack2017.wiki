### Background   
The Hindu Kush-Himalayan (HKH) region holds the largest mass of ice in Central Asia and is highly vulnerable to global climate change, experiencing significant warming (0.21 ± 0.08 ◦C/decade) over the past few decades (Gautam et al., 2009). There is a strong evidence connecting recession of glacier ice to climatic adjustments associated with global warming.The goal of this _#glacierhack_ session is to build on the findings of previous contributions towards glacier dynamics, glacier velocity measurements in particular by using high-resolution DEM products for the recent period. 

The Khumbu glacier in Nepal flows south-west from the Everest Massif. Around 40% of total coverage is at elevations above 6000 m. Previous field studies in the 1970s yield velocities around 70 m/yr in Everest Base Camp, 30 /yr in Gorak Shep, and 2 m/yr in Lobuche. Satellite feature tracking has been applied previously to Himalayan glaciers. A previous study found the lowermost 3-4 km of Khumbu to be stagnant while up glacier flow increases up to ~20 m/yr based on maximum detectable flow based on the 1992/2002 period using ERS-1/-2 SAR (Quincey et al. 2009). 

### Methods  
We used the NASA Ames Stereo Pipeline (ASP) correlator to generate ASP disparity maps.The ASP correlator is fast, memory-efficient, multi-threaded, and generalized. This means it can be used for efficient feature tracking operations on two arbitrary input rasters acquired at different times. The second step involved converting output ASP disparity map to m/yr. We used [vmap.py ](https://github.com/dshean/vmap) function (Shean, D.E.,, 2016). Once we tested this workflow on low-resolution DEMs, we processed the workflow for all possible pairs of DEMs generated for the 2013-2016 period which generated 235 velocity images.

For the code formats, refer to command-line examples [vmap.git](https://github.com/dshean/vmap)

![Figure 1. Workflow for glacier velocity mapping](https://github.com/dshean/glacierhack2017/blob/master/img/sft-workflow.png)
**Figure 1.** Workflow for glacier velocity mapping

![Khumbu test run](https://github.com/dshean/glacierhack2017/blob/master/img/khumbu_8m_test_run.png)
**Figure 2.** Velocity map for Khumbu using 8-m DEM for the 2015-2016 period using only one pair of DEMs.  

![](https://github.com/dshean/glacierhack2017/blob/master/img/mosaic-tile-0-median_fig.png)
**Figure 3.** Median velocity map (m/yr) for the 2013-2016 period. 
[Arcmap Figure](https://github.com/dshean/glacierhack2017/blob/master/img/Khumbu.jpg)

![khumbu - sentinel](https://github.com/dshean/glacierhack2017/blob/master/img/Khumbu_16vel_Sentenel.jpeg)
**Figure 4.** Velocity map for Khumbu between March 13 and November 19, 2016 using Sentinel-2.

### Requirements   
[NASA Ames Stereo Pipeline](https://ti.arc.nasa.gov/tech/asr/intelligent-robotics/ngt/stereo/#StereoPipeline)  
[vmap repository](https://github.com/dshean/vmap)  

### Optional  
[imview repository](https://github.com/dshean/imview)  

### References  

Gautam, R., Hsu, N.C., Lau, K.M., Tsay, S.C. and Kafatos, M., 2009. Enhanced pre‐monsoon warming over the Himalayan‐Gangetic region from 1979 to 2007. Geophysical Research Letters, 36(7).

Quincey, D.J., Luckman, A. and Benn, D., 2009. Quantification of Everest region glacier velocities between 1992 and 2002, using satellite radar interferometry and feature tracking. Journal of Glaciology, 55(192), pp.596-606.

Shean, D. E., O. Alexandrov, Z. Moratto, B. E. Smith, I. R. Joughin, C. C. Porter, Morin, P. J. 2016. An automated, open-source pipeline for mass production of digital elevation models (DEMs) from very high-resolution commercial stereo satellite imagery. ISPRS Journal of Photogrammetry and Remote Sensing. 116.
