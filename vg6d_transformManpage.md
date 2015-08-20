### Synopsis ###
Usage: vg6d_transform [options] inputfile outputfile

### Synopsis ###
(does it look better?)

Usage: `vg6d_transform [options] inputfile outputfile`


### Description ###
Gridded-field to gridded-field transformation application. It reads grib edition 1 and 2 and gdal-supported formats and zooms, interpolates or regrids data according to optional arguments. The whole input data file is read and organized in memory, transformed, and written on output. So it is possible to perform multi-field processing like wind component transformation, but memory constraints limit the number of input fields. The output file is specified in the form [output_driver:[output_template:]]pathname, when output_driver is grib_api, output_template may specify a file contaning a grib message to be used as a template for the output file.

### Options ###
` -v STRING, --trans-type=STRING`
> transformation type: 'inter' for interpolation, 'boxinter' for statistical interpolation on boxes, 'zoom' for zooming, 'boxregrid' for resolution reduction, 'metamorphosis' for keeping the same grid but changing e.g. the component flag, 'none' for no transformation (input/output only) [default=none]

` -z STRING, --sub-type=STRING`
> transformation subtype, for inter: 'near', 'bilin', for boxinter and boxregrid: 'average', 'stddev', 'max', 'min', for zoom: 'index', 'coord', 'coordbb', 'projcoord', for metamorphosis: 'all', 'maskvalid', 'maskinvalid', 'invalidset' [default=near]

` --extrap`
> enable extrapolation outside input grid, it works only for 'inter' transformations, use with care

` -u STRING, --type=STRING`
> projection and parameters of interpolated grid: it is a string as 'regular_ll', 'rotated_ll', 'UTM' [default=regular_ll]

etc. etc.

Automatically generated with the Fortran optionparser module and the `--help md` command-line option.