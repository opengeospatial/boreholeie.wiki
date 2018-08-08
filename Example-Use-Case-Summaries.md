This page summarizes the use cases to be demonstrated in the BoreholeIE with a user story

## Use Case template (please copy/paste/refine this below)
Who : name(organization)

Context : Generic sentence

Requirement towards the IE : Required information (concept), required IT formalism...


## Managing national borehole databank 
Who : Sylvain (BRGM)

Context : national obligation for drillers to declare where, how, ... they drilled a Borehole
and provide the description of what they observed (log) and associated documents (construction details)
In France every type of Borehole (actually every hole deeper than 10 meters) is to be declared even those used in Oil & Gas (embargo periods can apply).

Requirement towards the IE :
- borehole general details
- drilling details
- purpose/use
- raw log
- ...

## From raw driller log to geologist validated one
Who : Sylvain, Mickaël (BRGM)

Context: raw logs provided by drillers to their client, analyzed by geologist specialists of the area to generate 'validated' logs for the same borehole

Requirement towards the IE :
- a log = an observation
- an observation workflow

## Water well
Who : Sylvain (BRGM)

Context : National Ground Water Information Network

Requirement towards the IE:
- geo-resource (waterbody, aquifer) monitored (quantity, quality) or exploited (water abstraction 
- sensor system
- management zone around the well (to protect water resource)
- pump/aquifer test
- construction details/equipment

## Geothermal Boreholes
Who : Sylvain (BRGM)

Context : Geothermal probe deployment to assess subsurface heating storage capacity via Ground Thermal Response Testing (TRT).

Requirement towards the IE :
- 'geothermal log'
- Ground Thermal Response Testing (TRT) details
- Geo-ressource available (geothermal field)

## Borehole for geotechnical investigation
Who : Mickaël, Sylvain (BRGM)

Context : boreholes drilled for Geotechnical engineering projects (ex : tunnel, foundations, ...) to aquire knowledge of the subsurface. direct link with Building Information Models (BIM) activities

Requirement towards the IE :
- borehole general details
- drilling details
- detailed geotechnical tests results
- details observation acquired down the hole (ex : borehole televiewer)

## Generic positioning of features on a borehole coordinate system
Who : Eric (NR-CAN), Mickaël (BRGM)

- ability to position features from any domain along a borehole
- definition of various positioning systems (eg: tropari, absolute, relative, etc.)
- [Detailed Use case]((Use-Case)-Generic-Positionning-along-a-borehole)

## Representation of temporal information about and/or positioned on a borehole
Who : Eric (NR-CAN)

- representation of borehole status (active, inactive, in production, etc.) in time
- representation of changes to borehole (headwork, deepening, etc..)
- [Detailed use case]((Use-Case)-Representation-of-temporal-information-about-and-or-positioned-on-a-borehole)

## Core set of attribute to create a borehole vCard (c)2017 S.Grellet
Who : Eric (NR-CAN), Sylvain (BRGM)

Context : enhance discoverability of borehole data through the Web. For example, in the context of the EU EPOS research infrastructure, GeoSciML Lite BoreholeView was re-used and extended to provide Borehole summary information in order to facilitate borehole data discovery. This summary information could be considered as a vCard for the Borehole.
See : https://external.opengeospatial.org/twiki_public/GeoSciMLswg/SouthamptonGsmlSwgSept2017 -> Borehole_SimpleFeature_UML_model_Grellet.pptx


Requirement towards the IE :
- JSON-LD :representation of that Borehole vCard and associated data. Reusing practices summarized in the recent OGC Environmental Linked Feature Interoperability Experiment (ELFIE) would make a lot of sense


## Interoperable online submission of petroleum exploration borehole data from companies to government in Australia.
Who : Ollie (GA)
- similar to France use case for online reporting of borehole data
- currently there is no agreed data transfer format of well header data reporting in Australia other than providing a DOCX or PDF. Need to look at experimenting with submission in either WITSML or GeoSciML format.
- completion of this use case would require cooperation from a) the National Offshore Petroleum Titles Administrator (NOPTA), and b) a current petroleum exploration company in Australia. (It might be beyond the resources of this IE.)

## Delivery of petroleum well header data from Australian National Offshore Petroleum Information System (www.ga.gov.au/nopims)
Who : Ollie (GA)
- NOPTA are to construct a web service of their offshore petroleum wells database in 2018-9. Need to investigate delivery of that web service in WITSML/GeoSciML.

## Historical/non-structured data extraction
Who : Yan Liu (3GS)

Sylvain -> Yan : please refine my words on your use case
Context : extract content from reports (ex : pdf). Apply techniques such as natural language processing to extract knowledge and enrich the corresponding borehole(s?) representation in databases.

Requirement towards the IE :
- the IT formalism to describe the Borehole model applied should support the use case (ontologies, thesaurus)
- /!\ the natural language processing exercise is out of scope for the IE /!\

## Testing 3D/4D geologic model coherence
Who : Yan Liu (3GS)

Sylvain -> Yan : please refine my words on your use case
Context : A new log is generated in a region where a 3D/4D was produced based on pre-existing knowledge of the underground. The new information available should be used to validate/invalidate the model

Requirement towards the IE :
- how borehole log(s) are linked to 3D/4D underground descriptions

## Sharing borehole related vocabularies
Who : Yan Liu (3GS)

Sylvain -> Yan : please refine my words on your use case
Context : Various systems already have vocabularies describing boreholes and associated data. Vocabulary should be understood either as data structure (ontology, UML model,...) and/or codeLists/nomenclature/...

Requirement towards the IE :
- the IT formalism applied should support the use case (ontologies, thesaurus) in order to properly map the semantic umbrella produced by the IE to pre-existing vocabularies (provided those are exposed accordingly...)

## Spectrally Scanned Boreholes
Who : Peter Warren (CSIRO)

Context :  Mineral boreholes scanned with spectral reflectance logger. Australian National Virtual Core Library project. http://www.auscope.org/nvcl/

Requirement towards the IE :
- spectral reflectance logs