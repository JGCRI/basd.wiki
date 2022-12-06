# Bias Adjustment of Climate Data

## Intro 
Bias adjustment in this context refers to the adjustment of climate simulation data to be more similar to climate observational data. In this section we detail our interpretation and extension of methodology introduced by Stefan Lange's 'Trend-preserving bias adjustment and statistical downscaling with ISIMIP3BADD (v1.0)'. Lange is far from the first to develop a method for bias adjusting climate simulation data, but the crux of his method is a unified, parametric approach across variables. Additionally, Lange's approach differs from many of his predecessors' in it's order of operations. Lange proposes to do bias adjustment at the simulated data resolution, instead of at the observational resolution level. The `basd` Python package implements Lange's methodology, with extension to a larger selection of climate models, rather than just ISIMP3.

For example, let's say we have simulated, **daily**, gridded precipitation data from some climate model from 1950-2100. Then, assume we can find observational, daily, gridded precipitation data over a section of the historical period, say 1950-2010. The idea is simply to use what we know about the bias between the two historical datasets to inform the adjustment of the future simulated data.

## Methods
To begin with, the grid resolution of the observation and simulated datasets often won't be the same, and we should attempt to be flexible in this aspect. As per Lange, we being by re-gridding the observational dataset to have the same coordinate system and spatial resolution as the simulated climate data. In many cases this may often be done using simple aggregation. In cases when the resolutions are not nice factors, bilinear interpolation can be a good option. In fact, we can also use bilinear interpolation in some cases where we need to adjust the coordinate boundaries. For example if the simulated data has a grid cell overlapping the date-line, when the observational data begins at the date-line. 

`basd` makes use of another package for this initial re-gridding step: `xesmf` ([xesmf docs here](https://xesmf.readthedocs.io/en/latest/)). This is a powerful package that makes use of the Earth System Modeling Framework (ESMF) backend and a ton of functionality for processing gridded data. Unfortunately because of this, `xesmf` is only available on MacOS and Linux machines. We plan to provide an alternative re-gridding framework in the future which will not limit who can use it. That said, for best results it is sometimes suggested to process input grids to their working dimensions before running `basd`, as `basd` may not be able to handle arbitrarily sized grids on a case-by-case basis. We are working to make this step more robust.

Adjust Full Grid

Adjust Single Location
* Non-parametric quantile mapping
* Trend preservation methods
* Parametric Quantile Mapping
    * MLE fitting

Climatology Scaling
* Smoothing
    * [Credit for aggregation algorithm](http://p-nand-q.com/python/algorithms/searching/max-sliding-window.html)
* Scaling
* CCS transfer

Parameter Options
* Max scale factor
* Adjust p-values