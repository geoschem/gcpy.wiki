This page outlines the capabilities of GCPy with links to detailed function documentation. 

* [Spatial Plotting](#spatial)
    * [Single Panel Plots](#single)
    * [Six Panel Run Comparison Plots](#six)
    * [Comprehensive Benchmark Plotting](#benchmark_plot)
* [Table Creation](#table)
    * [Budget Tables](#budget)
    * [Mass Tables](#mass)
    * [Emissions Tables](#emissions)
    * [Comprehensive Benchmark Tables](#benchmark_tables)
* [Regridding](#regrid)
    * [General Cubed-Sphere <-> Lat/Lon Regridding](#general_regrid)
    * [Stretched-Grid Support](#sg)

<a name="spatial"/>

## Spatial Plotting

One hallmark of GCPy is easy-to-use spatial plotting of GEOS-Chem data. Available plotting falls into two layouts: single panel (one map of one variable from a dataset) and six panel (six maps comparing a variable between two datasets). The maps in these plots can display data at a single vertical level of your input dataset or in a zonal mean for all layers of the atmosphere.

<a name="single"/>

### Single Panel Plots

Single panel plots are generated through the `plot.single_panel` function. `plot.single_panel` uses Matplotlib and Cartopy plotting capabilities while handling certain behind the scenes operations that are necessary for plotting GEOS-Chem data, particularly for cubed-sphere and/or zonal mean data. 
```python
import xarray as xr
import gcpy.plot as gcplot
import matplotlib.pyplot as plt
ds = xr.open_dataset('GEOSChem.Restart.20160701_0000z.nc4')
#plot surface Ozone over the North Pacific
gcplot.single_panel(ds['SpeciesRst_O3'].isel(lev=0), title='Surface Ozone over the North Pacific', extent=[80, -90, -10, 60])
plt.show()
```
[[images/single_panel_single_level.png]]
```python
#plot global zonal mean of Ozone
gcplot.single_panel(ds['SpeciesRst_O3'], plot_type='zonal_mean', title='Global Zonal Mean of Ozone')
plt.show()
```
[[images/single_panel_zonal_mean.png]]

An example single panel plotting script can be found at `examples/plotting/plot_single_panel.py`. Complete documentation can be found in [the single_panel entry of the GCPy Handbook](GCPy_Handbook#single_panel).

<a name="six"/>

### Six Panel Comparison Plots

Six panel plots are used to compare results across two different model runs. Single level and zonal mean plotting options are both available. The two model runs do not need to be the same resolution or even the same grid type (GEOS-Chem Classic and GCHP output can be mixed at will). 

```python
import xarray as xr
import gcpy.plot as gcplot
import matplotlib.pyplot as plt
gcc_ds = xr.open_dataset('GEOSChem.SpeciesConc.20160701_0000z.nc4')
gchp_ds = xr.open_dataset('GCHP.SpeciesConc.20160716_1200z.nc4')
#Plot comparison of surface ozone over the North Pacific
gcplot.compare_single_level(gcc_ds, 'GEOS-Chem Classic', gchp_ds, 'GCHP', varlist=['SpeciesConc_O3'], extra_title_txt='Surface')
plt.show()
```
[[images/six_panel_single_level.png]]
```python
#Plot comparison of global zonal mean ozone
gcplot.compare_zonal_mean(gcc_ds, 'GEOS-Chem Classic', gchp_ds, 'GCHP', varlist=['SpeciesConc_O3'])
plt.show()
``` 
[[images/six_panel_zonal_mean.png]]

An example six panel plotting script can be found at `examples/plotting/plot_comparisons.py`. Complete documentation can be found in the [single level](GCPy_Handbook#single_level) or [zonal_mean](GCPy_Handbook#zonal_mean) sections of the GCPy Handbook.

<a name="benchmark_plot"/>

### Comprehensive Benchmark Plotting

The GEOS-Chem Support Team uses comprehensive plotting functions from `benchmark.py` to generate full plots of benchmark diagnostics. Functions like `benchmark.make_benchmark_conc_plots` by default create plots for every variable in a given collection (e.g. `SpeciesConc`) at multiple vertical levels (surface, 500hPa, zonal mean) and divide plots into separate folders based on category (e.g. Chlorine, Aerosols). The GCST uses full benchmark plotting / table scripts found in `benchmarks/` that execute these functions. Full documentation on the benchmark plotting functions can be found [here](GCPy_Handbook#benchmark_plotting).

<a name="table"/>

## Table Creation

GCPy has several dedicated functions for tabling GEOS-Chem output data in text file format. These functions and their outputs are primarily used for model benchmarking purposes. 

<a name="budget"/>

### Budget Tables

Currently, budget tables can be created for "operations" (table shows change in mass after each category of model operation, as contained in the GEOS-Chem `Budget` diagnostics) or in overall averages for different aerosols or the Transport Tracers simulation.

Operations budget tables are created using the `benchmark.make_benchmark_operations_budget` function and appear as follows:

[[images/budget_table.png]]

Full documentation on budget table creation can be found [here](GCPy_Handbook#budgets).

<a name="mass"/>

### Mass Tables

The `benchmark.make_benchmark_mass_tables` function uses species concentrations and info from meteorology files to generate the total mass of species in certain areas (currently global or only the troposphere). An example table is shown below:

[[images/mass_table.png]]

Full documentation on mass table creation can be found [here](GCPy_Handbook#mass).

<a name="emissions"/>

### Emissions Tables

The `benchmark.make_benchmark_emis_tables` function creates tables of total emissions categorized by species or by inventory. Examples of both emissions table types are shown below:

[[images/emissions_totals.png]]
[[images/inventory_totals.png]]
## Regridding

<a name="general_regrid">

### General Regridding Rules: StretchedGrid <-> Cubed-sphere -> Lat/Lon

GCPy supports regridding of all GEOS-Chem grid types, though there are limitations. Latitude/longitude grids (the grid format of GEOS-Chem Classic) can be regridded to other lat/lon resolutions, but cannot be regridded to cubed-sphere format at this time. Cubed-sphere grids (the grid format of GCHP) can be regridded to other cubed-sphere resolutions, to lat/lon format, or to the new stretched-grid format. Stretched-grids can be regridded to cubed-sphere format (and thus indirectly to lat/lon format). 

When plotting data of differing grid types or resolutions using `compare_single_level` or `compare_zonal_mean`, GCPy will choose the highest resolution among the two input datasets if the datasets share a grid type, unless otherwise specified. Additionally, GCPy will choose the lowest "complexity" grid type of the input datasets, i.e. if a cubed-sphere dataset and a lat/lon dataset are passed to `compare_single_level`, the comparison grid will be lat/lon. Note that this automatic regridding only occurs for the difference plots (the bottom four in a figure) in `compare_single_level`; the raw values from each dataset are plotted on their native grid in the two plots at the top of a figure. All zonal mean plots automatically regrid to lat/lon.

For more extensive regridding information, visit the [regridding page of the GCPy Handbook](GCPy_Handbook#regridding).

<a name="sg">

### Stretched-Grid Support

