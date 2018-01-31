To be reviewed by:
- Senior Electoral Advisor (Greg Byrom)
- Deputy Surveyor General (Anselm Haanen)

Other interested parties:
- Developer consultant / contract (Nyall Dawson / North Road?)
- RepComm chair (Natalie McNaught)

# Functional
| **#** | **Title** | **Description** | **Success Criteria** | **Priority** |
| --- | --- | --- | --- | --- |
| Business | Scenario Management | Application must have functionality to save an electoral scenario, create new scenarios, and go back to previous scenarios – branching, creating, saving, noting which is the currently active scenario. At least 30 scenarios to be catered for. <li>Outputs of scenarios – output the electorate boundaries with names, pre-populate with Current Name and Proposed Name if they are changed</li> | Scenario management works as expected with the ability to switch between them as required| M |
| Functional | Multi-Window functionality | Application requires multiple map windows showing different map scales and layers at the same time on the same screen | Able to see the effects of changes made in one window immediately in another in context | M |
| Functional | API Interaction | Application passes scenario information to the API developed by Statistics NZ as per the 2018 Census - Electoral API Interface Design Document, and accepts recalculated population statistics | Interaction with API endpopints working as expected | M |
| Functional | Population and percentage display | When re-categorising meshblocks from one electorate to another, populations and percentages of both electorates should be recalculated and displayed immediately. Each meshblock can only belong to ONE General Electorate (GED) and ONE Maori electorate (MED) | Population/percentage display on map works as expected | M |
| Business | Local data storage | Application must have the ability to store the scenario data with population stats calculated and returned by the API, for offline working | Working offline works as expected | HP |
| Business | Population projection | Application needs to store latest electorate populations as well as projections for populations, to work with the best available data | Can work with projected population statistics on the basis of boundary changes that are made in scenarios | M |
| Business | Offline working | Application must not depend on the API and must have the ability to work independently of network access | Can run without network access and perform all tasks except API interaction | HP |
| Business | Visualisation of meshblock categorisations | Application must have a way to tell visually which electorate a meshblock is in (this MAY be based on a standard colour scheme to be pre-determined) | Can distinguish which meshblocks are in which electorates visually, e.g. by colour and clearly defined boundaries | M |
| Functional | Output electorate boundaries | Application must have a way to dissolve the meshblock boundaries (internal to the electorates) to create a polygon dataset of electorates with populations and percentages, as well as dissolving out the offshore areas that have no populations | Electorate boundaries created from the application on the basis of meshblock boundaries | M |
| Functional | Layer control | Application must have basic layer control – scale management and override, switch layers off and on, switch labelling off and on, etc | Layer control implemented | M |
| Functional | Legend | Application must show a legend on-screen, and be able to customise it automatically based on which layers are currently on/off | Legend implemented | HP |
| Functional | Contextual information | Application must be able to display contextual information / layers as required to perform decision making | Multiple layers of contextual information can be displayed on each map window and switched on and off by the user | M |
| Functional | Security | Application must be capable of working through a secure connection to transmit and receive data via the Statistics NZ API, transport integration will be secured to TLS1.2 standard, mutual authentication will apply with IP whitelisting (if possible) | Application works through a secure connection possibly with a VPN to a whitelisted IP address | M |
| Functional | Undo facility | Multiple levels of undo | User is able to undo previous operations back to a previously known-good situation without corrupting the scenario | M |
| Business | Contiguity check | When meshblock boundaries are dissolved leaving behind the electorate boundaries, a check should be run to ensure all electorate boundaries are contiguous - except the ones that are known not to be | Contiguity check is able to identify any electorates that aren't contiguous, or ones that are which shouldn't be | M |
| Business | Identify change | Identify changed areas - overlay old electorates with new electorates to see where changes have occurred, for a particular scenario | Change areas can be easily identified visually and populations in them can be queried | O |
| Business | Objections layer | Objections to the proposed boundaries need to be imported from GIS files so that each can be dealt with separately under a particular scenario | Objections can be imported from external source and dealt with individually in the application | O |
| Functional | Offshore meshblocks | Application must contain the ability to tag which meshblocks are “offshore” so we don’t try to use zero-population ones | Offshore meshblocks tagged and able to be selected by non-spatial query | HP |

# Business
| **#** | **Title** | **Description** | **Success Criteria** | **Priority** |
| --- | --- | --- | --- | --- |
| B1 | Import new meshblock layer | Import meshblock data to replace an older layer at time of update and/or split/nudge of a meshblock | Application can use the new meshblock layer without further configuration | M |
| B2 | Re-categorise meshblock(s) | Move meshblocks from one electorate to another by: <ul><li>Mouse click to select one or multiple meshblocks, move on on-screen map window.</li><li> Choosing target and source electorates for following operations which are then specified by attribute table or by mouse click.</li><li>Dragging boundary of electorate from one side of a meshblock to another to expand/contract electorate.</li></ul>Discover the effect of this on population counts of Source and Target electorates. Need to know which electorate is which visually | Meshblocks can be re-categorised to a new meshblock by hand easily and populations/percentages recalculated immediately without further intervention by the user | M |
| B3 | Create scenario(s) | Create a new scenario based on a previous scenario (Scenario 1 = current boundaries) | Ability to create and save a scenario, with populations and percentages for each electorate | M |
| B4 | Dissolve meshblock boundaries | Generate electorate boundaries from scenarios <ul><li>This should be linked to the electorates table so we can produce maps from it showing the data</li></ul> | Spatial dissolve to create a new electorate set from the latest meshblock boundaries dataset works as expected | M |
| B5 | Data export | Export the latest electoral boundary data (Provisional / Proposed / Final boundaries) to: <ul><li>Third-party contractor for creating media maps</li><li>Export the same data to web mapping application</li></ul> | Data export works as expected and data can be imported into a third-party application such as Mapinfo, ArcGIS or a web mapping application | M |
| B6 | Create scenarios | Application must be able to create and save and return to previous scenarios of electoral boundaries. A scenario consists of: <ul><li>Table of meshblocks and which electorate they are assigned with scenario numbers (columns S1, S2 etc)</li><li>Table of electorates with populations, percentages, projections etc.</li></ul> | Scenarios created/saved is a function of the applicationa nd works as expected | M |
| B7 | Recalculating populations and percentages | Recalculating on the fly populations of electorates when meshblocks are moved from one electorate to another – assuming that the initial recalculation is based on simple addition and subtraction of the changes rather than recalculating the whole electorate populations | Recalculation of populations happens every time a boundary is moved | M |
| B8 | Optimise speed | Optimise speed in terms of: <ul><li>Data processing and boundary movement/meshblock re-categorisation </li><li>Population/percentage recalculation speed </li><li>Speed of opening scenarios.</li></ul> This can be achieved by: <ul><li>If you’re looking up the same tables they don’t need to be closed and re-opened. Closing a scenario and opening another should involve movement of the boundaries AND the assigned meshblocks for each electorate. </li><li>Changes to a scenario only need to involve assigned meshblocks.</li></ul> | User satisfaction with the speed of opening/closing scenarios and of meshblock boundary movement between electorates is high. | HP |
| B9 | Naming/Numbering of electorates | Electorates should be able to be named and numbered from within the application | Data can be entered to name/number electorates so that when a new electorate is created, the numbers can be shifted accordingly and the names updated | M |
| B10 | New electorate creation | The application must enable the adjustment of boundaries to create one or more new electorates, should these be required, on the basis of increased population in certain areas and the decisions made as to where to move boundaries | New electorates can be created from within the application | M |

# Notes
Each of these things could be a function – button or screen within the app. Each needs to be documented in its own right.


# Out of Scope of development contract
- Map production for commission reports, templates, and other material:
<ul>
| **#** | **Title** | **Description** | **Success Criteria** | **Priority** |
| --- | --- | --- | --- | --- |
| NF1 | Electorate mapping | North Island, South Island and Maori electorate maps, as well as national GED electorate map | Electorate maps able to be produced | O |
| NF2 | Mini-maps | Produce mini-maps output for Surveyor-General reports showing where the boundary was and where it's going to, for each change from previous electorates | Mini-maps output able to be produced | O |
</ul>

- Splitting / Nudging of meshblocks - this is to be done by Stats NZ on request from the RC when required on the basis of the boundaries defined by use of the application


# Prioritisation scale
M - Mandatory requirement. The product is not acceptable unless these requirements are satisfied
HP - High Priority requirement. The product is acceptable without it, but with constraints that may mean other requirements are not able to be met, and workarounds would need to be found.
D - Desirable requirement. Would enhance the product, but the product is not unacceptable if absent. Implement unless the cost is too high or the timeframe can not be met.
O - Optional requirement. Product functions that may or may not be worthwhile
