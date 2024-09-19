---
title: HLS Dataset
---




# Harmonised Landsat Sentinel 2 (HLS)

* Data offers observations approximately every two to three days.
* It consists of two data products:
  - The **L30 product**, derived from Landsat 8 and 9 data
  - and the **S30 product**, derived from Sentinel-2 data.
* The integration of HLS ensures that the data from both Landsat 8 and 9 (at 30-meter resolution and 16-day repetition) and Sentinel-2A/B (at 10 to 20-meter resolution and five-day repetition) can function as a unified collection.
* HLS data products enhance the current public remote sensing capabilities for land monitoring, especially considering observation frequency.
* The integration of HLS ensures that the data from both Landsat 8 and 9 (at 30-meter resolution and 16-day repetition) and Sentinel-2A/B (at 10 to 20-meter resolution and five-day repetition) can function as a unified collection.
* With HLS, observations of the land surface can now be captured at a remarkable 30-meter resolution approximately every two to three days.
* Each HLS tile is identifiable by its UTM zone and latitude band. Tiles have dimensions of 3,660×3,660 pixels, which is 109.8×109.8 km² in area, and slightly overlap each other. 
* HLS provides up to 15 imaging channels ranging from visible to thermal infrared bands. as follows



## Bands of HLS
Here are the 16 imaging channels of the HLS dataset:

1 Band (Coastal/Aerosol):
* Wavelength: 433–453 nm (Landsat 8) / 443 nm (Sentinel-2)
* Purpose: Used for coastal water and aerosol studies.

2 Band (Blue):
* Wavelength: 450–515 nm (Landsat 8) / 490 nm (Sentinel-2)
* Purpose: Useful for water body studies, atmospheric correction, and vegetation analysis.

3 Band (Green):
* Wavelength: 525–600 nm (Landsat 8) / 560 nm (Sentinel-2)
* Purpose: Used for assessing plant vigor and health, as well as water quality.

4 Band (Red):
* Wavelength: 630–680 nm (Landsat 8) / 665 nm (Sentinel-2)
* Purpose: Primarily used for vegetation and soil discrimination, and for calculating vegetation indices like the NDVI (Normalized Difference Vegetation Index).

5 Band (Near-Infrared - NIR):
* Wavelength: 845–885 nm (Landsat 8) / 842 nm (Sentinel-2)
* Purpose: Critical for vegetation analysis, water body differentiation, and biomass estimation.

6 Band (Shortwave Infrared - SWIR1):
* Wavelength: 1560–1660 nm (Landsat 8) / 1610 nm (Sentinel-2)
* Purpose: Used for detecting moisture content in soil and vegetation, as well as for cloud and snow differentiation.

7 Band (Shortwave Infrared - SWIR2):
* Wavelength: 2100–2300 nm (Landsat 8) / 2190 nm (Sentinel-2)
* Purpose: Used for detecting mineral composition and for monitoring vegetation moisture.

8 Band (Panchromatic - Landsat only):
* Wavelength: 500–680 nm
* Purpose: Provides higher spatial resolution (15 m), primarily for improving the sharpness of the visible bands through pan-sharpening.

9 Band (Narrow Near-Infrared - Sentinel-2 only):
* Wavelength: 865 nm
* Purpose: Specifically used for improved vegetation analysis and water body mapping.

10 Band (Water Vapor - Sentinel-2 only):
* Wavelength: 945 nm
* Purpose: Primarily used for detecting atmospheric water vapor content and for cloud detection.

11 Band (Cirrus - Landsat only):
* Wavelength: 1360–1380 nm
* Purpose: Used to detect cirrus clouds, which are difficult to detect using visible and NIR bands.

12 Band (Thermal Infrared - TIRS1 - Landsat only):
* Wavelength: 10.60–11.19 μm
* Purpose: Measures thermal infrared radiation, useful for studying surface temperature, evapotranspiration, and water stress.

13 Band (Thermal Infrared - TIRS2 - Landsat only):
* Wavelength: 11.50–12.51 μm

* Purpose: Similar to Band 11, used for land surface temperature measurements and for detecting heat patterns.

* Wavelength: 2200 nm
* Purpose: Useful for assessing vegetation water content and distinguishing between various soil and mineral types.

15 BandQA (Quality Assessment):
* Purpose: Used for data quality purposes such as cloud masking and atmospheric correction.


Additional Notes:
Landsat has 11 bands (including panchromatic and thermal bands), while Sentinel-2 provides 13 spectral bands (covering additional spectral regions and narrower bands, especially in the NIR).
The HLS dataset harmonizes the data to a 30-meter spatial resolution, even though some Sentinel-2 bands offer finer native resolution (e.g., 10 meters for some bands).
This harmonization ensures consistent surface reflectance products across the spectral range for both Landsat and Sentinel-2 imagery, facilitating accurate and continuous monitoring of land cover and ecosystem dynamics.


