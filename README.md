# Awesome Hydrography [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Measuring and charting the seafloor and water bodies.

## Contents

- [Hydrographic and Oceanographic GitHub Organizations](#hydrographic-and-oceanographic-github-organizations)
- [Data Readers](#data-readers)
- [Data Analysis and Processing](#data-analysis-and-processing)
- [Acquisition Interfacing](#acquisition-interfacing)
- [Data Download](#data-download)
- [Specialized Tools](#specialized-tools)

## Hydrographic and Oceanographic GitHub Organizations

- [HydrOffice](https://github.com/hydroffice)
- [ausseabed](https://github.com/ausseabed)
- [noaa-ocs-hydrography](https://github.com/noaa-ocs-hydrography)
- [Rijkswaterstaat](https://github.com/Rijkswaterstaat)
- [UK Hydrographic Office](https://github.com/UKHO)
- [pyoceans](https://github.com/pyoceans)
- [OpenNavigationSurface](https://github.com/OpenNavigationSurface)

## Data Readers

- [GDAL](https://pypi.org/project/GDAL/) - This is the PyPI library for [GDAL](https://github.com/OSGeo/gdal), a translator library for raster and vector geospatial data formats (Python, C/C++).
- [PDAL](https://pypi.org/project/PDAL/) - This is the PyPI library for [PDAL](https://pdal.io/), a library for translating and manipulating point cloud data. It is very much like the GDAL library which handles raster and vector data (Python, C/C++).
- [pktrigg/pyall](https://github.com/pktrigg/pyall) - A native Python reader for Kongsberg ALL file format (Python).
- [valschmidt/kmall](https://github.com/valschmidt/kmall) - A native Python reader for Kongsberg KMALL file format. Note that there is also a fork [ausseabed/kmall](https://github.com/ausseabed/kmall) maintained by [ausseabed](https://github.com/ausseabed) (Python).
- [pyxtf](https://github.com/oysstu/pyxtf) - A Python library for reading and writing eXtended Triton Format (XTF) files (Python).
- [OpenNavigationSurface/BAG](https://github.com/OpenNavigationSurface/BAG) - The reference implementation for the BAG format maintained by [OpenNavigationSurface](https://github.com/OpenNavigationSurface). GDAL includes this reference implementation (Python, C/C++).
- [hyo2_bag](https://github.com/hydroffice/hyo2_bag) - A [HydrOffice](https://github.com/hydroffice) library for the BAG format (Python).
- [hyo2_soundspeed](https://github.com/hydroffice/hyo2_soundspeed) - A [HydrOffice](https://github.com/hydroffice) library to read, write, and manage sound speed profiles from a diverse set of formats (Python).
- [s100py](https://github.com/noaa-ocs-s100/s100py) - Python utilities from NOAA OCS for Working with IHO S-100 Data Formats.
- [MBES-lib](https://github.com/CIDCO-dev/MBES-lib) - C++ readers for .all, kmall, s7k, XTF.
- [gsfu](https://github.com/valschmidt/gsfu) - Python library and command line utility for indexing, reading, and writing Generic Sensor Format (GSF) sonar data files.
- [pynmea2](https://github.com/Knio/pynmea2) - Python library for parsing the NMEA 0183 protocol (GPS).

## Data Analysis and Processing

- [Pydro](https://nauticalcharts.noaa.gov/data/tools-apps.html) - A packaged distribution of an [extensive toolset](https://svn.pydro.noaa.gov/Docs/html/Pydro/program_list.html) for working with hydrographic data. This is maintained and distributed by [noaa-ocs-hydrography](https://github.com/noaa-ocs-hydrography) and [HydrOffice](https://github.com/hydroffice) (Python).
- [MB-System](https://github.com/dwcaress/MB-System) - An open source software package for the processing and display of bathymetry and backscatter imagery data derived from multibeam, interferometry, and sidescan sonars (C/C++).
- [hyo2_qc](https://github.com/hydroffice/hyo2_qc) - Quality Control Tools for Ocean Mapping.
- [CUDEM](https://github.com/ciresdem/cudem) - Tools for integrating DEMs from diverse topographic and bathymetric sources.

## Acquisition Interfacing

- [hyo2_kng](https://github.com/hydroffice/hyo2_kng) - A [HydrOffice](https://github.com/hydroffice) library and apps for Kongsberg Maritime's SIS data interaction (Python).
- [7k](https://github.com/Teledyne-Marine/access) - Teledyne Marine 7k protocol for marine sensor interfacing. Requires access approval (C/C++).

## Data Download

- [noaa_coops](https://github.com/GClunies/noaa_coops) - Python wrapper for [NOAA CO-OPS Tides & Currents](https://tidesandcurrents.noaa.gov/) data (Python).
- [noaabathymetry](https://github.com/noaa-ocs-hydrography/noaabathymetry) - Python tool for downloading public bathymetric data from NOAA.

## Specialized Tools

- [pyBathySfM](https://github.com/geojames/pyBathySfM) - Python tool for performing bathymetric refraction correction on Structure from Motion datasets (Python).
- [vyperdatum](https://github.com/noaa-ocs-hydrography/vyperdatum) - NOAA VDatum grids in PROJ to transform points and GDAL supported raster files between vertical datums.

## Contributing

Contributions welcome! Read the [contribution guidelines](contributing.md) first.
