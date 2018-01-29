To be reviewed by:
- Senior Electoral Advisor (Greg Byrom
- Deputy SG (Anselm Haanen)

Other interested parties:
- Developer (Nyall Dawson / North Road?)
- RepComm chair (Natalie McNaught)

# Functional
| **#** | **Title** | **Description** | **Success Criteria** | **Priority** |
| --- | --- | --- | --- | --- |
| F1 | Multi-Window functionality | Multiple maps at same time different scales different info… Purpose of each? | Able to see multiple windows at different scales showing different layers and the effects of each change in context | H |
| F2 | API Interaction | Interaction with Stats API for population statistics | API data can be transferred on the fly to recalculate population statistics | H |
| F3 | | When shift population from one electorate to another, must show populations of affected electorates, and percentages | | |
| F4 | | Send scenario through API to Stats | | |
| F5 | | Take API data and store it | | |
| F6 | | Store latest total electorate population and the projections for these, these will be updated when updated API data is available – can be done on the fly if connected to the API | | |
| F7 | | Not depend on API – need for offline access and recalculation when required | | |
| F8 | | Must be a way to tell visually which electorate a meshblock is in | | |
| F9 | | Must be a way to dissolve the meshblocks and create the polygon of the electorate, also dissolve the offshore areas out | | |
| F10 | | Ability to tag which meshblocks are “offshore” so we don’t try to use zero-population ones – use Stats categorisation if there is one (legal ones need complete electorate, final and consultation maps need it, but other maps don’t) | | |
| F11 | | Basic layer control – scale management and override / off/on easily | | |
| F12 | | Legend on-screen | | |
| F13 | | Contextual information including layer sets (TA data etc) | | |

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
