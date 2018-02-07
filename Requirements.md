# Reviewers
To be reviewed by:
- Senior Electoral Advisor (Greg Byrom)
- Deputy Surveyor General (Anselm Haanen)

Other interested parties:
- Developer consultant / contract (Nyall Dawson / North Road?)
- Representation Commission (RC) chair (Natalie McNaught)

# Definitions:
<ul><li><b> Electorate</b> - An area represented by a particular parliamentary seat in the New Zealand parliament. NOTE: The word Electorate in New Zealand is used in place of "Electoral District" in other parts of the world, i.e. it means an area, not the people within it. The boundaries of an electorate are defined by the meshblock boundaries and cannot deviate from these - this application does not define boundaries (the Representation Commission may however request a boundary movement (split/nudge) on the basis of decisions made during the redistricting process).</li>
<li><b> Meshblock</b> - an area defined by Statistics NZ within which the population is known (from the latest census). An electorate is made up of multiple meshblocks. Meshblocks have two separate populations: a General Population (GEP) which is used in calculating General Electorate populations, and a Maori population (MEP) used in calculating Maori electorate populations.</li>
<li><b> Scenario</b> - a particular set of electorates into which meshblocks are categorised, that the Representation Commission has decided to save for further work, or as a candidate for a provisional, proposed or final set of electorates.</li>
<li><b> Split/Nudge</b> - a change to the boundary of a Statistics NZ meshblock, either by splitting an existing meshblock in two (resulting in creation of a new meshblock) or by moving the boundary between one meshblock and another to reduce the size of one and increase the size of the other.</li>
<li><b> GEP</b> - General Electoral Population, from Statistics NZ</li>
<li><b> MEP</b> - Maori Electoral Population, from Statistics NZ</li>
<li><b> General Electorate</b> - an electorate of which the General population is known from adding up the GEP from the meshblocks within it. General Electorates do not overlap with each other but do overlap with Maori electorates. North Island and South Island General Electorates have slightly different population quotas and can be treated separately.</li>
<li><b> Maori Electorate</b> - an electorate of which the Maori population is known from adding up the MEP from the meshblocks within it. Maori Electorates do not overlap with each other but do overlap with General electorates. Maori Electorates cover the whole of New Zealand and all have the same population quota.</li>
<li><b> Quota</b> - the General or Maori population (whichever applies) that is aimed for, for each electorate, when generating a set of electorates.</li>
<li><b> Tolerance</b> - A variation above or below the quota for an electorate which is allowed for when generating electorate areas. This is defined as +/-5%.</li>
<li><b> Projections</b> - the projected percentage variation of an electorate's projected population from the projected quota in 2020 and 2023. Provided by Statistics NZ.</li></ul>


# Business requirements
| **#** | **Title** | **Description** | **Success Criteria** | **Priority** |
| --- | --- | --- | --- | --- |
| B1 | Electoral Redistricting | Application is to provide electoral redistricting function for the New Zealand Electoral Commission (EC), as required by the Representation Commission (RC), to create electorates in accordance with the wishes of the RC and on the basis of population statistics by meshblock provided by Statistics New Zealand via an API. The application must allow electorates to be adjusted and refined multiple times using multiple scenarios on the basis of their populations, constituted from the meshblocks inside them, allowing for a quota with a 5% tolerance for each electorate | Electoral redistricting is able to be performed by technical representatives and the Senior Electoral Advisor, at the direction of the Representation Commission members or the Surveyor General, both in the office and in Commission meetings | M |
| B2 | Scenario Management | Application must be able to save an electorate scenario that the commission wishes to work on for later, and go back to previous scenarios (Scenario 1 = current electorates) – branching, creating, saving the current electorate set as a scenario with date/time etc., updating scenarios, noting which is the currently active scenario. Up to 30 scenarios to be catered for. <ul><li>Outputs of scenarios – output the electorates with names, pre-populate with Current Name and Proposed Name if they are changed</li></ul>A scenario consists of: <ul><li>Table of meshblocks and which electorate they are assigned with scenario numbers (columns S1, S2 etc)</li><li>Table of electorates with populations, percentages, projections etc.</li></ul> | <ul><li>Ability to create and save a scenario, with populations and percentages for each electorate</li><li>Scenarios created/saved is a function of the application and works as expected</li></ul> | M |
| B3 | Population projection (see Definitions) | Application needs to store projections for populations, to work with the best available data | Can work with projected population statistics on the basis of changes that are made in scenarios | M |
| B4 | Import new meshblock layer | Import meshblock data to replace an older layer at time of update and/or split/nudge of a meshblock, and update all scenarios with it (See F16) | Application can use the new meshblock layer without further configuration | M |
| B5 | Re-categorise meshblock(s) | Application must have the ability to re-categorise meshblocks from one electorate to another (See F1) and update population counts of Source and Target electorates (See B8). Application must show which electorate is which visually, what the variation from the electorate's quota is, and any variations greater than the limits should be flagged to be dealt with | Meshblocks can be re-categorised to a new electorate by hand easily and populations/percentages recalculated immediately without further intervention by the user | M |
| B6 | Identify change | Identify changed areas - overlay old electorates with new electorates to see where changes have occurred, for a particular scenario | Change areas can be easily identified visually and populations in them can be queried | O |
| B7 | Objections layer | Objections to the proposed electorates need to be imported from GIS files so that each can be dealt with separately | Objections can be imported from external source and dealt with individually and collectively in the application | O |
| B8 | Recalculating populations and percentages | Recalculating populations of electorates when meshblocks are re-categorised from one electorate to another. The initial recalculation is based on simple addition and subtraction of the changes rather than recalculating the whole electorate populations | Recalculation of populations happens immediately every time a proposed change is made | M |
| B9 | Optimise speed | Optimise speed in terms of: <ul><li>Meshblock re-categorisation to a new electorate </li><li>Population/percentage recalculation speed </li><li>Speed of opening scenarios.</li><li>QA checks on contiguity of electorates (See F14)</li></ul> | User satisfaction with the speed of opening/closing scenarios and of meshblock re-categorisation between electorates is high. | M<br/><br/><br/>M<br/><br/>HP<br/><br/>D |
| B10 | Naming/Numbering of electorates | Electorates should be able to be named and numbered when a scenario is saved | Data can be entered to name/number electorates so that when a new electorate is created, the electorate numbers can be updated accordingly, and the new electorate named | M |
| B11 | Electorate creation/deletion | The application must enable the creation and/or deletion of one or more new electorates, on the basis of population variation in certain areas since the previous RC cycle and the numbers of people choosing the Maori or General Electoral Options | Electorates can be created and deleted from within the application | M |
| B12 | Log all operations | Application must store the status of any import, export and API operations (with the API developed by Statistics NZ as per the [2018 Census - Electoral API Interface Design Document](https://linzone/id:A2863965), including: <ul><li>The scenario the operation applies to</li><li>The names of the files being modified/created/deleted</li><li>The version imported/exported</li><li>Date/Time of import/export</li><li>Name of the user performing the operation</li><li>What process is being performed (e.g. API processes, manual import of meshblocks, etc)</li></ul> | Application is able to track all operations performed and enables the user to review and undo (see F11) the operations as required | M |
| B13 | Track split and nudge requests | Application must enable the storage of meshblocks that the RC wishes to split and/or nudge, and enable the operator to draw on-screen where the split/nudge needs to occur, so this information can be fed back to Statistics NZ via a screenshot or GIS file. Performing the split/nudge is out of scope (See NF3). | Operator is able to draw requests for splits/nudges on-screen and save the results which will be sent to Statistics NZ by secure email | M |
| B14 | Offline working | Application must not depend on the API and must have the ability to work independently of network access | Can run without network access and perform all tasks except API interaction | M |


# Functional requirements
| **#** | **Title** | **Description** | **Success Criteria** | **Priority** |
| --- | --- | --- | --- | --- |
| F1 | Re-categorise meshblock(s) from one electorate to another | Application must have the ability to recategorise meshblocks from one electorate to another (See B5). The method for doing this is to be determined based on simplicity and intuitiveness, but may consist of one or more of: <ul><li>Mouse click to select one or multiple meshblocks, re-categorise by dragging on the on-screen map window</li><li> Choosing target and source electorates for following operations which are then specified by attribute table or by mouse click</li><li>Dragging the boundary between two electorates across one or multiple meshblocks to add and subtract those meshblocks from the electorates on either side of that boundary</li></ul>Recalculations must happen immediately at the completion of the operation | Meshblocks can be re-categorised in an efficient and simple to understand way, and populations re-calculated, using the mapping interface and/or attribute tables | M |
| F2 | Multi-Window functionality | Application requires multiple map windows showing different map scales and layers at the same time on the same screen | Able to see the effects of changes made in one window immediately in another in context | M |
| F3 | API Interaction | Application passes scenario information for a specified scenario to the API developed by Statistics NZ as per the [2018 Census - Electoral API Interface Design Document](https://linzone/id:A2863965), and accepts recalculated electorate population and projection data from the API | Interaction with API endpoints working as expected | M |
| F4 | Population and percentage display | When re-categorising meshblocks from one electorate to another, populations and percentages should be displayed on the affected electorates on the main map screen | Population/percentage of quota display on map, as well as the variation from the quota, works as expected | M |
| F5 | Visualisation of meshblock categorisations | Application must have a way to tell visually which electorate a meshblock is in (this MAY be based on a standard colour scheme to be pre-determined, at this stage we envisage that colours will be fixed and unchangeable except for that of the electorate boundaries) and allow the user to change the symbols/colours of label text. | Can distinguish which meshblocks are in which electorates visually, e.g. by colour and clearly defined electorate boundaries | M |
| F6 | Output electorates (meshblock boundary dissolve) | Application must have a way to dissolve the meshblock boundaries (internal to the electorates) to create a spatial table of electorates with populations, percentages of quota, and projections. This also includes dissolving out the offshore areas that have no populations <ul><li>This should be linked to the electorates table so we can produce maps from it</li></ul> | Spatial dissolve to create a new electorate set from the latest meshblock set works as expected | M |
| F7 | Layer control | Application must have basic layer control – scale management and override, switch layers off and on, switch labelling off and on, etc | Layer control implemented | M |
| F8 | Legend | Application must show a legend on-screen, and be able to customise it automatically based on which layers are currently on/off | Legend implemented | HP |
| F9 | Contextual information | Application must be able to display contextual information / layers as required to support meshblock reclassification decisions and as supplied by LINZ, styled as required (styles to be determined) | Multiple layers of contextual information can be displayed on each map window and switched on and off by the user | M |
| F10 | Security | Application must be capable of working through a secure connection to transmit and receive data via the Statistics NZ API, transport integration will be secured to TLS1.2 standard, mutual authentication will apply with IP whitelisting (if possible) | Application works through a secure connection possibly with a VPN to a whitelisted IP address | M |
| F11 | Undo facility | Multiple levels of undo | User is able to undo previous operations back to a previously known-good situation without corrupting the scenario | HP |
| F12 | Offshore meshblocks | Application must contain the ability to tag which meshblocks are “offshore” so we don’t try to use zero-population ones | Offshore meshblocks tagged and able to be selected by non-spatial query | HP |
| F13 | Local data storage | Application must have the ability to store the scenario data with population stats calculated and returned by the API, for offline working (See B14) | Working offline works as expected | HP |
| F14 | Contiguity and sense check | When meshblock boundaries are dissolved leaving behind the electorates, a check will be run to ensure all electorates are contiguous - except the ones that are known not to be (list to be provided by Statistics NZ). Each meshblock must only belong to ONE General Electorate (GED) and ONE Maori electorate (MED) | Contiguity check is able to identify any electorates that aren't contiguous and should be, or ones that are which shouldn't be | M |
| F15 | Data export | Export the specified scenario data (Provisional / Proposed / Final electorates) along with a log of the data exported including all required log details (See B12) | Data export works as expected and data can be imported into a third-party GIS or web mapping application, or portions used for media release | M |
| F16 | Data import | Import the latest meshblock set from Stats NZ via API (usually after a split/nudge or other reasons why the meshblock pattern changes - at least one major update is expected during the time the commission is sitting) | Application is able to import and work with a new meshblock pattern replacing the old one seamlessly including the possibility for new or changed meshblocks (requiring recalculation of populations, percentages of quota and projections for all current scenarios - see B4) | M |
| F17 | Speed Optimisation for scenarios | Scenario opening speed needs to be as fast as possible. This can be achieved by: <ul><li>When looking up the same tables they don’t need to be closed and re-opened. Closing a scenario and opening another should involve re-categorisation of the assigned meshblocks for each electorate, not closing and re-opening the meshblock table </li><li>Changes to a scenario only need to involve assigned meshblocks.</li></ul> | Scenarios take minimal time to load | D |


# Out of Scope of development contract
- Map production for commission reports, templates, and other material:

| **#** | **Title** | **Description** | **Success Criteria** | **Priority** |
| --- | --- | --- | --- | --- |
| NF1 | Electorate mapping | North Island, South Island and Maori electorate maps, as well as national GED electorate map | Electorate maps able to be produced | M |
| NF2 | Mini-maps | Produce mini-maps output for Surveyor-General reports showing where the boundary was and where it's going to, for each change from previous electorates | Mini-maps output able to be produced | M |
| NF3 | Splits/Nudges | Splitting and Nudging of electorate boundaries which will be performed by Statistics NZ at the request of the RC | Splits/Nudges are able to be exported as GIS files as per requirements of the RC and imported as complete meshblocks via a new meshblock pattern | O |


# Notes
<li> Many fot he requirements above could be a function within the application implemented by a button or similar user interface control. Each needs to be documented.</li>
<li> Some functions here may require no development as they are built-in software functions, these will only need to be exposed to the user interface rather than built from scratch.</li>


# Assumptions
<li> The application and all produced mapping will use the current NZTM projection</li>
<li> Development will be based on QGIS, version to be determined. It is envisioned that QGIS 3.0 will be most suitable for this project to reduce development time, this will depend on its release date</li>
<li> The data used for development will be based on the data used for the previous RC cycle, and any new data required will be supplied by LINZ</li>
<li> RC members will be able to propose splits/nudges of meshblocks via the application, and their requests will be passed back to Statistics NZ as per NF3. Statistics NZ will perform the split/nudge</li>


# Dependencies
<li> LINZ/Stats NZ to supply a full list of meshblocks that can be excluded from the QA processes</li>
<li> LINZ/Stats NZ to supply a full list of oceanic meshblocks and their electorates</li>


# Prioritisation scale
<ul><b>M</b> - Mandatory requirement. The product is not acceptable unless these requirements are satisfied</ul>
<ul><b>HP</b> - High Priority requirement. The product is acceptable without it, but with constraints that may mean other requirements are not able to be met, and workarounds would need to be found.</ul>
<ul><b>D</b> - Desirable requirement. Would enhance the product, but the product is not unacceptable if absent. Implement unless the cost is too high or the timeframe can not be met.</ul>
<ul><b>O</b> - Optional requirement. Product functions that may or may not be worthwhile</ul>
