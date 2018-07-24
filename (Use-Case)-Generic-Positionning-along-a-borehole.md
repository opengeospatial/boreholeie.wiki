# UC Position Arbitratry feature along a borehole

This use case describes the need to provide various communities, possibly outside geoscience, with a consistent way to present their data in the context of a borehole.    This might mean a pattern over existing model (such as O&M) or by proposing new features. It might also extent to communities with well developed model that includes the concept of borehole and allow them to tie features of their model and expose them using the "standard" borehole.  

I guess this use case really is, a client should be able to plot a "borehole" dataset, whatever the content.

This use case should also explore the various ways to express relative and absolute geometries and how to encode, and convert from one representation to another one.  This might involve proposed API to convert between various representations (OGC Topic 19, Linear Referencing OGC 10-030 , ISO 19148)


## Examples

Delivering element of, for exemple, CityGML, in a borehole (drilling underground through floors and walls) .  The model should provide a way (or one or more patterns) to wrap (hosted) CityGML into a borehole form.

Exposing a mixture of data from GeoSciML and GWML into a single Borehole

Exposing data that is not following OGC standard (non feature model, or maybe even under an encoding not supported by OGC).



## Requirements

* shall not force any modification to hosted model (ie, CityGML)
* the borehole positionning should provide enough information for a client application to plot the extent of the features on a 3D map, regardless of the hosted model
* a data provider shall be able to provide its data using various referencing system and be able to convert from one to the other (so, the positionning system shall provide all the necessary information to do so)

