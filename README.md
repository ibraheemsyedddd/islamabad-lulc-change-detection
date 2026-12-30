# Islamabad Land Cover Change, 2016 to 2025

**Random Forest · Landsat 8 (30 m) · Overall accuracy 87.3%**

Satellite-based classification showing the land cover of Islamabad in 2016 and 2025.

![Islamabad land cover maps](maps/islamabad_lulc_2016_2025.png)

## Classes

Built-up · Vegetation · Cropland · Barren · Water

## Data and method

- Landsat 8 Collection 2 Level 2 (USGS), cloud cover under 20%
- October to November median composites
- Bands B2 to B7, NDVI, NDBI and MNDWI
- Supervised classification with Random Forest

## Limitations

Built-up, barren and cropland areas can be confused in this classification, so the change results are preliminary.
