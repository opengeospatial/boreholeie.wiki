# Summary
A borehole vCard enables to discover borehole data through the Web.
It contains core information describing a borehole, and provides enough 'hooks' to connect to the underneath borehole information system.

The description below stems from EPOS which, building on GeoSciML Lite, EPOS expressed a first list of needs for the vCard. See : https://external.opengeospatial.org/twiki_public/GeoSciMLswg/SouthamptonGsmlSwgSept2017 -> Borehole_SimpleFeature_UML_model_Grellet.pptx

# Terms
## Concept/Feature: Borehole
Definition : "A borehole is the generalized term for any narrow shaft drilled in the ground.". INSPIRE definition (removing ", either vertically, horizontally, or inclined." from the initial GeoSciML one).

## Properties/Attributes
### identifier
### name
### description
### purpose
### status
### drillingMethod
### operator
### driller
### drillStartDate
### drillEndDate
### startPoint
### inclinationType
### boreholeMaterialCustodian
### boreholeLength_m
### elevation_m
### elevation_srs
### positionalAccuracy
### source
### parentBorehole_uri
### metadata_uri
### genericSymbolizer
### shape
### cored
### accessToPhysicalDrillCore
### boreholeUse
### relatedFeature
link to more complex description 
- geophysicalLogs
- geologicalDescription
- groundWaterLevel
- groundWaterChemistry
- rockGeochemistry
- poreGasChemistry
- geoTechnicalInfo

