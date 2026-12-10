# Urbanisation and Vegetation Change in Accra (1999-2020)

**Undergraduate Group Project | GEOG 327: Introduction to Remote Sensing and GIS**  
Department of Geography and Resource Development  
University of Ghana | 2021

## Project Overview

This group project examined changes in vegetation and built-up land cover in Accra between 1999 and 2020. The analysis used Landsat 7 satellite imagery and Remote Sensing and GIS techniques to compare land-cover patterns across the two image dates.

The work was completed as part of the undergraduate GEOG 327 coursework in 2021. The satellite images represent the study periods, not the date the coursework was completed.

## Study Area and Data

The study focused on the Accra Metropolitan Area. Landsat 7 images for January 1999 and January 2020 were obtained from the United States Geological Survey (USGS). ENVI 5.0 was used to process and analyse the satellite imagery.

## Methodology

### 1. Satellite Image Preprocessing

The downloaded satellite images were prepared before classification. The processing steps described in the project report were:

- **Gap filling:** Applied to address scan-line gaps in the satellite imagery.
- **Radiometric calibration:** Applied to the image bands before combining them.
- **Layer stacking:** Bands 4, 5 and 1 were combined to create composite images for the study area.

The resulting composites were used as inputs for the subsequent land-cover analysis.

#### Processed Landsat Composite - 1999

![Processed Landsat composite of Accra for 1999](images/landsat-accra-1999-composite.jpg)

*Figure 1 from the original project report.*

#### Processed Landsat Composite - 2020

![Processed Landsat composite of Accra for 2020](images/landsat-accra-2020-composite.jpg)

*Figure 2 from the original project report.*

### 2. Supervised Land-Cover Classification

The processed imagery was classified using supervised Maximum Likelihood Classification in ENVI 5.0. The project grouped the image features into land-cover classes, including vegetation, built-up areas, soil and water bodies.

Post-classification processing was used to assign display colours to the classes. Vegetation was represented in green, soil in brown, built-up areas in magenta and water bodies in blue.

#### Classified Image - 1999

![Land-cover classification of Accra for 1999](images/land-cover-classification-accra-1999.jpg)

*Figure 3 from the original project report.*

#### Classified Image - 2020

![Land-cover classification of Accra for 2020](images/land-cover-classification-accra-2020.jpg)

*Figure 4 from the original project report.*

### 3. Spatial Subsetting and Filtering

The Accra Metropolitan Area was extracted from the classified imagery through spatial subsetting. A low-pass filter was then applied to the subset images to produce a smoother display. These steps were carried out for the 1999 and 2020 images.

### 4. Land-Cover Change Detection

The classified images for 1999 and 2020 were compared in ENVI 5.0 using the Change Detection Statistics tool. The project used the resulting statistics to examine changes in vegetation, built-up areas and other land-cover classes.

The change-detection output reported the following image-difference values:

| Land-cover class | Reported image difference (pixels) |
|---|---:|
| Built-up | +40,319 |
| Vegetation | -7,577 |

The positive value for built-up areas indicates an increase in the classified pixel count, while the negative value for vegetation indicates a decrease in the classified pixel count between the two dates.

![Change detection statistics for the 1999 and 2020 classified images](images/change-detection-statistics.jpg)

*Figure 5 from the original project report. The screenshot shows the ENVI Change Detection Statistics output with the Pixel Count tab selected.*

### 5. Normalized Difference Vegetation Index (NDVI)

The Normalized Difference Vegetation Index (NDVI) was calculated for the 2020 image using the near-infrared and red bands. Band 4 was used as the near-infrared band and Band 3 as the red band. The calculation was performed in ENVI using Band Math:

```math
NDVI = \frac{B4-B3}{B4+B3}
```

The project used the NDVI output to examine vegetation condition and density. The report records sampled values below 0.2 within the Accra Metropolitan Area and interpreted these readings as indicating limited healthy vegetation.

![NDVI output for the Accra Metropolitan Area](images/ndvi-accra-metropolitan-area.jpg)

*Figure 6 from the original project report. The original ENVI screenshot is reproduced to retain the output as documented in the coursework.*

## Summary of Findings

The project report described a reduction in vegetation and an increase in built-up areas across the Accra Metropolitan Area between 1999 and 2020. Its change-detection output recorded a vegetation image difference of -7,577 pixels and a built-up image difference of +40,319 pixels. The NDVI analysis was also interpreted in the report as showing limited healthy vegetation in the study area.

These findings reflect the image classification and interpretation documented in the undergraduate group project.

## Tools and Data Sources

| Tool or source | Use in the project |
|---|---|
| ENVI 5.0 | Satellite image preprocessing and analysis |
| Landsat 7 | Satellite imagery for 1999 and 2020 |
| United States Geological Survey (USGS) | Source of satellite imagery |
| Maximum Likelihood Classification | Supervised land-cover classification |
| ENVI Change Detection Statistics | Comparison of classified images |
| ENVI Band Math | NDVI calculation |

## Techniques Applied

- Landsat satellite image preprocessing
- Gap filling and radiometric calibration
- Band combination and layer stacking
- Supervised Maximum Likelihood Classification
- Post-classification processing
- Spatial subsetting of the study area
- Low-pass filtering
- Land-cover change detection
- Normalized Difference Vegetation Index calculation
- Interpretation of vegetation and built-up land-cover patterns

## Project Context and Scope

This was an undergraduate group project completed in 2021 for GEOG 327: Introduction to Remote Sensing and GIS at the University of Ghana. The repository presents selected figures and a summary of the group's approach as documented in the original coursework report.

The analysis compares two image dates, 1999 and 2020. The report presents land-cover change statistics and NDVI interpretation, but does not provide a separate statistical correlation coefficient or a formal classification accuracy assessment. The findings should therefore be understood in the context of the methods and results reported for this coursework project.
