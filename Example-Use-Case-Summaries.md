This page summarizes the use cases to be demonstrated in the BoreholeIE with a user story

## Use Case template (please copy/paste/refine this below). 
Who : name(organization)

Context : Generic sentence

Requirement towards the IE : Required information (concept), required IT formalism...


## 1/ Managing national borehole databank 
Who : Sylvain (BRGM), Martin Nayembil (BGS), John Sharples (BOM)

Context : national obligation for drillers to declare where, how, ... they drilled a Borehole
and provide the description of what they observed (log) and associated documents (construction details)
In France every type of Borehole (actually every hole deeper than 10 meters) is to be declared even those used in Oil & Gas (embargo periods can apply). Similarly in Australia, any bore drilled for groundwater must be reported.

Requirement towards the IE :
- borehole general details
- drilling details
- purpose/use
- raw log
- site data, i.e. elevations, location, etc
- ... all the information needed to curate Borehole data coming from drillers

## 2/ From raw driller log to geologist validated one
Who : Sylvain, Mickaël (BRGM)

Context: raw logs provided by drillers to their client, analyzed by geologist specialists of the area to generate 'validated' logs for the same borehole

Requirement towards the IE :
- a log = an observation
- an observation workflow

## 3/ Water well
Who : Sylvain (BRGM), Martin Nayembil (BGS), John Sharples (BoM), Eric Boisvert (GSC)

Context : National Ground Water Information Network

Requirement towards the IE:
- geo-resource (waterbody, aquifer) monitored (quantity, quality) or exploited (water abstraction 
- sensor system
- management zone around the well (to protect water resource)
- pump/aquifer test
- construction details/equipment

## 4/ Geothermal Boreholes
Who : Sylvain (BRGM), Martin Nayembil (BGS) 

Context : Geothermal probe deployment to assess subsurface heating storage capacity via Ground Thermal Response Testing (TRT). But also construction details specific to geothermal exploitation (ex : geothermal doublets).

Requirements towards the IE :
- 'geothermal log'
- Ground Thermal Response Testing (TRT) details
- Geothermal doublets : coupled borehole 
- Geo-ressource available (geothermal field)

[Use case 4 vocabulary](https://github.com/opengeospatial/boreholeie/wiki/(Use-Case-Vocabulary)-geothermal-borehole)

## 5/ Borehole for geotechnical investigation
Who : Mickaël (BRGM), Jean-François (Energistics), Martin Nayembil (BGS) 

Context : boreholes drilled for Geotechnical engineering projects (ex : tunnel, foundations, ...) to aquire knowledge of the subsurface. direct link with Building Information Models (BIM) activities

Requirement towards the IE :
- borehole general details
- drilling details
- detailed geotechnical tests results
- details observation acquired down the hole (ex : borehole televiewer)

## 6/ Generic positioning of features on a borehole coordinate system
Who : Eric (NR-CAN), Mickaël (BRGM), Henning Lorenz (UU)

- ability to position features from any domain along a borehole
- definition of various positioning systems (eg: tropari, absolute, relative, etc.)
- [Detailed Use case]((Use-Case)-Generic-Positionning-along-a-borehole)

## 7/ Representation of temporal information about and/or positioned on a borehole
Who : Eric (NR-CAN), Ollie (GA)

- representation of borehole status (active, inactive, in production, etc.) in time
- representation of changes to borehole (headwork, deepening, etc..)
- [Detailed use case]((Use-Case)-Representation-of-temporal-information-about-and-or-positioned-on-a-borehole)

## 8/ Core set of attribute to create a borehole vCard (c)2017 S.Grellet
Who : Eric (NR-CAN), Sylvain (BRGM), Henning Lorenz (UU)

Context : enhance discoverability of borehole data through the Web. For example, in the context of the EU EPOS research infrastructure, GeoSciML Lite BoreholeView was re-used and extended to provide Borehole summary information in order to facilitate borehole data discovery. This summary information could be considered as a vCard for the Borehole.
See : https://external.opengeospatial.org/twiki_public/GeoSciMLswg/SouthamptonGsmlSwgSept2017 -> Borehole_SimpleFeature_UML_model_Grellet.pptx

Requirement towards the IE :
- JSON-LD :representation of that Borehole vCard and associated data. Reusing practices summarized in the recent OGC Environmental Linked Feature Interoperability Experiment (ELFIE) would make a lot of sense
- for the JSON-LD context we will need a reference ontology to point to

[Use case 8 vocabulary](https://github.com/opengeospatial/boreholeie/wiki/(Use-Case-Vocabulary)-borehole-vCard)

## 9/ Delivery of petroleum well header data and downhole log data from Geoscience Australia and the Australian National Offshore Petroleum Information System (www.ga.gov.au/nopims)
Who : Ollie (GA), Jean-François (Energistics)
- Compare NOPIMS and GA data models to Energistics and EPOS models to identify issues of any missing elements or modelling differences. Suggest amendments to EPOS conceptual model where required.
- Develop database mappings for NOPTA and GA to construct web services of their borehole data using an agreed model developed in the IE.

## 10/ Historical/non-structured data extraction
Who : Yan Liu (3GS)

Sylvain -> Yan : please refine my words on your use case
Context : extract content from reports (ex : pdf). Apply techniques such as natural language processing to extract knowledge and enrich the corresponding borehole(s?) representation in databases.

Requirement towards the IE :
- the IT formalism to describe the Borehole model applied should support the use case (ontologies, thesaurus)
- /!\ the natural language processing exercise itself is out of scope for the IE /!\

## 11/ Testing 3D/4D geologic model coherence
Who : Yan Liu (3GS), Josh Lieberman (OGC)

Sylvain -> Yan : please refine my words on your use case
Context : A new log is generated in a region where a 3D/4D was produced based on pre-existing knowledge of the underground. The new information available should be used to validate/invalidate the model

Requirement towards the IE :
- how borehole log(s) are linked to 3D/4D underground descriptions


## 11/ Correlation of Geological Models, Geophysical Investigations and Borehole Logs in Scientific Infrastructures
Who: Rainer Haener (GFZ)

Context: Establishing the utilisation of borehole information within geoscientific infrastructures and communities

### User Stories and Stakeholder Requirements
1.	Supporting scientists in the creation of detailed subsurface models that have been validated on the basis of borehole logs
Borehole measurements are nearly the only way to verify geological or geophysical models derived from indirect investigation methods, like for example Magnetotellurics. For this reason, it is essential to establish the means that are suitable to exchange borehole information like lithostratigraphical logs within the various communities without the need to implement the processing each time anew.
2.	Provision of a common and unified subsurface model for the management and planning of exploration wells
### Use Cases
1.	Adaption and adjustment of Geological Models regarding depth information of Geological Structures
2.	Matching of Geological Structures (e.g. horizons) with Seismic Profiles
3.	Lithological Classification from Borehole Logs (core samples)
4.	Approximation (e.g. Kriging) of Geological Models (e.g. horizons) based on Borehole Logs
5.	Neural Network Cluster Analysis of Logs from geographically distributed Boreholes in order to determine and correlate matching sequences
### Requirements
1.	The Infrastructure shall provide both, Geological Models and Borehole Logs in a common and standardised encoding
### Test Cases
1.	Recognition of Geological Structures (e.g., horizons) from Borehole Logs

## 12/ Sharing borehole related vocabularies
Who : Yan Liu (3GS), Ollie Raymond (GA)

Rainer -> Yan: "Sharing borehole related vocabularies" is a requirement!

Sylvain -> Yan : please refine my words on your use case

Context : Various systems already have vocabularies describing boreholes and associated data. Vocabulary should be understood either as data structure (ontology, UML model,...) and/or codeLists/nomenclature/...

Requirement towards the IE :
- the IT formalism applied should support the use case (ontologies, thesaurus) in order to properly map the semantic umbrella produced by the IE to pre-existing vocabularies (provided those are exposed accordingly...). For example, expose the list of GeoSciML vocabularies that relate to boreholes.

## 12/ Utilisation of Semantic Information
Who: Rainer Haener (GFZ)

Context: Establishing a registry that maintains and manages the manifold of terms, concepts and relations between the scientific communities

### User Stories and Stakeholder Requirements
1.	Provision of a knowledge management that supports a scientist in retrieving and processing information from geographically distributed and heterogeneous Borehole Information Systems
In order to retrieve information from geographically distributed and heterogeneous systems, it is essential to establish common vocabularies that specify the terms, which are needed to identify the desired information across system and domain boundaries. A geologist for example is interested in boreholes that have reached a horizon of a certain age. According information is often encoded via the term “lastHorizon”, which however is not common among all of the various communities within the various drilling domains. Moreover, the information itself like the chrono or lithostratigraphical assignment varies significantly for example across German state boundaries. 
2.	Harmonisation and Mapping of geological information across system, domain and states boundaries
### Use Cases
1.	Calibration and Mapping of geological logs regarding stratigraphic and lithological terms across both, domain and state geological borders in a Scientific Infrastructure
2.	Harmonisation of Vocabularies
### Requirements
1.	Agreed upon Dictionaries and Vocabularies (Code-Lists)
2.	All Vocabularies shall be available via common and well-known encodings
3.	The Infrastructure shall provide a Registry for Dictionaries and Vocabularies that can be accessed via standardised services.
4.	The Infrastructure shall provide a service for the automated transformation and mapping of encodings of Vocabularies used in different states and domains
5.	If common Vocabularies are not established, Thesauri and Gazetteers have to be provided
### Test Cases
1.	Mapping of two artificially created borehole logs using lithological terms from different states or domains and creation of a new Log based on a harmonised vocabulary
2.	Searching for boreholes, in which the drilled “last horizon” has an age greater than the Tertiary
3.	Searching for boreholes with a “final depth” greater than 5000m
4.      to be continued

## 13/ Analysis on core & result positionning down the hole
Who : Peter Warren (CSIRO), Mickaël Beaufils (BRGM), Henning Lorenz (UU)

ex Spectrally Scanned Boreholes
Context :  Mineral boreholes scanned with spectral reflectance logger. Australian National Virtual Core Library project. http://www.auscope.org/nvcl/

Scanning the core in the tray.
Result is a downhole log

Requirement towards the IE :
- spectral reflectance logs. Quite dense data

## 14/ Serving shapshot(s) from drill site (uncurated) database for off-site science decision support
Who: Henning Lorenz (UU)

Context: Decision making support exists in commercial drilling management software and is often focussed on the technical drilling parameters. This use case explores in how far the model (eposb) chosen by the BoreholeIE is suitable for near-real time provision of scientific information from the drill site to the scientific manager (PI, or responsible geologist at ore exploration drillings) in order to provide sufficient information and support for off-site decision making and required control of the latter.
Basic requirements: A drilling (project) that has basic to advanced on-site documentation (core or cutting description, sampling, preliminary downhole logging data, etc.) that is stored in a data base; basic drilling information is stored in a data base; internet connection at the drill site.

Requirement towards the IE:
- Define the on-site data base(s) to be tested (example: ICDP's drilling information system (DIS), => need example for e.g. exploration)
- Mapping of the database to the model chosen by the BoreholeIE (eposb) => see also use cases #6 and #13
- Check whether relevant ontologies and vocabularies can be integrated in a quick and easy way in the initial data collection (avoid classification and translation of data base content to the model) => see also use case #12
- Explore how the information can be digested in a proper way by the end user (starting from, e.g. QGIS App-Schema plugin, and discuss potential specific solutions)
- ? more to be defined
- how to time stamp everything and roll-back to a previous version of the instance

## 15/ Borehole Management
Who: Rainer Haener (GFZ)

Context: Establishing a system that is capable of managing boreholes () on the basis of information from current and historic drilling campaigns

### User Stories and Stakeholder Requirements
1.	Proactive management of drill risks
2.	Planning of borehole locations
3.	Web-based and real-time support of operators and scientists
### Use Cases
1.	Determination of best suited locations on the basis of geological/geophysical models
2.	Analysis of drill risks on the basis of archives of Borehole Logs and Events
3.	Early detection and prevention of drilling risks based on neural networks, e.g., Stuck pipes or Kicks 
### Requirements
1.	The System shall provide an archive of Borehole Logs and Events from completed drilling campaigns
2.	The System shall provide Borehole Logs and Events in real time as well as in a common and standardised encoding
### Test Cases
1. Determination of a risk in an artificially created Borehole Log, based on a trained Neural Network
2. to be continued


