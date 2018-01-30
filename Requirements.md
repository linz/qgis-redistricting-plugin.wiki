To be reviewed by:
- Senior Electoral Advisor (Greg Byrom
- Deputy SG (Anselm Haanen)

Other interested parties:
- Developer (Nyall Dawson / North Road?)
- RepComm chair (Natalie McNaught)

# Functional
| **#** | **Title** | **Description** | **Success Criteria** | **Priority** |
| --- | --- | --- | --- | --- |
| F1 | Multi-Window functionality | Application requires multiple map windows showing different map scales and layers at the same time on the same screen | Able to see the effects of changes made in one window immediately in another in context | H |
| F2 | API Interaction | Application passes scenario information to the API developed by Statistics NZ as per the 2018 Census - Electoral API Interface Design Document, and accepts recalculated population statistics | Interaction with API endpopints working as expected | H |
| F3 | Population and percentage display | When re-categorising meshblocks from one electorate to another, populations and percentages of both electorates should be recalculated and displayed immediately | Population/percentage display on map works as expected | H |
| F4 | Local data storage | Application must have the ability to store the scenario data with population stats calculated and returned by the API, for offline working | Working offline works as expected | M |
| F5 | Population projection | Application needs to store latest electorate populations as well as projections for populations, to work with the best available data | Can work with projected population statistics on the basis of boundary changes that are made in scenarios | H |
| F6 | Offline working | Application must not depend on the API and must have the ability to work independently of network access | Can run without network access and perform all tasks except API interaction | M |
| F7 | Visualisation of meshblock categorisations | Application must have a way to tell visually which electorate a meshblock is in (this MAY be based on a standard colour scheme to be pre-determined) | Can distinguish which meshblocks are in which electorates visually, e.g. by colour and clearly defined boundaries | H |
| F8 | Output electorate boundaries | Application must have a way to dissolve the electorate boundaries to create a polygonised dataset of electorates with populations and percentages, as well as dissolving out the offshore areas that have no populations | Electorate boundaries created from the application on the basis of meshblock boundaries | H |
| F9 | Layer control | Application must have basic layer control – scale management and override, switch layers off and on, switch labelling off and on, etc | Layer control implemented | H |
| F10 | Legend | Application must show a legend on-screen, and be able to customise it automatically based on which layers are currently on/off | Legend implemented | M |
| F11 | Contextual information | Application must be able to display contextual information / layers as required to perform decision making | Multiple layers of contextual information can be displayed on each map window and switched on and off by the user | H |
| F12 | Security | Application must be capable of working through a secure connection to transmit and receive data via the Statistics NZ API, transport integration will be secured to TLS1.2 standard, mutual authentication will apply with IP whitelisting (if possible) | Application works through a secure connection possibly with a VPN to a whitelisted IP address | H |

# Non-Functional
| **#** | **Title** | **Description** | **Success Criteria** | **Priority** |
| --- | --- | --- | --- | --- |
| NF1 | | Visualisation multiple layers | | |
| NF2 | | Contextual information | | |
| NF3 | | Associate/categorisation or a meshblock to an electorate | | |
| NF4 | | Split/Nudge meshblocks | | |
| NF5 | | Naming/Numbering of electorates | | |
| NF6 | | Each meshblock can only belong to one electorate | | |
| NF7 | | Ability to Split/Nudge meshblocks to put them into separate electorates | | |
| NF8 | | Utilise the spatial interface to move meshblocks from one electorate to another – process to change this and discover the effect on population counts – Source and Target electorates | | |
| NF9 | | Scenario Management – functionality to save a scenario, create new scenarios and go back top previous scenarios – branching, creating, saving, active scenario, going back to select a different one. At least ten scenarios? (Check number from last time) | | |
| NF10 | | North Island, South Island and Maori electorates – should we treat each separately? Need to make maps of all NZ etc. later | | |
| NF11 | | Pick target and source electorate for selected meshblocks, send all of them at once, and knowing which electorate is which | | |
| NF12 | | Undo facility – multiple levels of undo | | |
| NF13 | | Tests to be run – check areas are contiguous (a few aren’t) | | |
| NF14 | | Outputs of scenarios – output the boundaries with names, pre-populate with Current Name and Proposed Name if they are changed | | |
| NF15 | | Produce mini-maps output for SG reports showing where boundary was and where it’s going to | | |
| NF16 | | Variation / chloropleth maps to show changes in population | | |
| NF17 | | Possibly need to identify changed areas – overlay old electorates with new electorates, show where change has occurred | | |
| NF18 | | Possibility for mapping of objections… | | |
| F9 | Offshore meshblocks | Application must contain the ability to tag which meshblocks are “offshore” so we don’t try to use zero-population ones | | |

# Business
| **#** | **Title** | **Description** | **Success Criteria** | **Priority** |
| --- | --- | --- | --- | --- |
| B1 | | Import new meshblock layer | | |
| B2 | | Send scenario to API, return data | | |
| B3 | | Move meshblocks from one electorate to another (most important/basic) | | |
| B4 | | Create a new scenario based on a previous scenario (Scenario 1 = current boundaries) | | |
| B5 | | Generate electorate boundaries from scenarios (dissolve etc) <ul><li>This should be linked to the electorates table so we can produce maps from it showing the data – particularly useful for the web mapping</li></ul> | | |
| B6 | | Export the data <ul><li>Third-party contract for creating media maps – pass data to Corelogic/Critchlow/whoever</li><li>Export to web mapping – same data</li></ul> | | |
| B7 | | Building maps – various different types (not for contract: one-off GIS exercises): <ul><li>Provisional boundaries report maps</li><li>Thematic mapping – chloropleth / etc (some of them based on provisional boundaries)</li><li>Overview maps</li></ul> | | |
| B8 | | Scenario consists of: <ul><li>Table of meshblocks and which electorate they are assigned with scenario numbers (columns S1, S2 etc)</li><li>Table of electorates with populations, percentages, projections etc.</li></ul> | | |
| B9 | | Recalculating on the fly populations of electorates when meshblocks are moved from one to the other – assuming that the initial recalculation is based on simple addition and subtraction of the changes rather than recalculating the whole electorate populations | | |
| B10 | | Optimise speed – particularly of opening scenarios, if you’re looking up the same tables they don’t need to be closed and re-opened. Closing a scenario and opening another should involve movement of the boundaries AND the assigned meshblocks for each electorate. Changes to a scenario only need to involve assigned meshblocks. (Need to write this better) | | |
| B11 | | Process for replacing meshbock pattern and updating all the scenarios at the same time (Roger question?)
| | |
| B12 | | | | |
| B13 | | | | |
| B14 | | | | |
| B15 | | | | |

Each of these things needs to be a function – button or screen within the app. Each needs to be documented
