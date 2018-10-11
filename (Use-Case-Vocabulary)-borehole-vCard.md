# Summary
A borehole vCard enables to discover borehole data through the Web.
It contains core information describing a borehole, and provides enough 'hooks' to connect to the underneath borehole information system.

The description below stems from EPOS which, building on GeoSciML Lite, expressed a first list of needs. For more context, see : https://external.opengeospatial.org/twiki_public/GeoSciMLswg/SouthamptonGsmlSwgSept2017 -> Borehole_SimpleFeature_UML_model_Grellet.pptx
The reference to the controlled list of terms identified in EPOS to be used for some properties have been removed in the descriptions below.

# Terms
## Concept/Feature: Borehole
Definition : "A borehole is the generalized term for any narrow shaft drilled in the ground.". INSPIRE definition (removing ", either vertically, horizontally, or inclined." from the initial GeoSciML one).

## Properties/Attributes
### identifier
A unique identifier for the borehole and should be formatted as an absolute URI conformant to RFC 3986.
_source : EPOS_

### name
A human-readable display name for the borehole.
_source : EPOS_

### description
A human-readable description for the borehole. 
_source : EPOS_

### purpose
The purpose for which the borehole was drilled.
_source : GeoSciML_

### status
The current status of the borehole.
_source : GeoSciML_

### drillingMethod
The drilling method used for this borehole.
_source : GeoSciML_

### operator
The organisation or agency responsible for commissioning of the borehole (as opposed to the agency which drilled the borehole).
_source : GeoSciML_

### driller
The organisation responsible for drilling the borehole (as opposed to commissioning the borehole).
_source : GeoSciML_

### drillStartDate
The date of the start of drilling formatted according to ISO8601 (e.g., 2012-03-17).
_source : GeoSciML_

### drillEndDate
The date of the end of drilling formatted according to ISO8601 (e.g., 2012-03-28).
_source : GeoSciML_

### startPoint
The position relative to the ground surface where the borehole commenced.
_source : GeoSciML_

### inclinationType
### boreholeMaterialCustodian
### boreholeLength_m
### elevation_m
### elevation_srs
### positionalAccuracy
### source
### parentBorehole_uri
### metadata_uri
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

