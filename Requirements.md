To be reviewed by:
- Senior Electoral Advisor (Greg Byrom
- Deputy SG (Anselm Haanen)

Other interested parties:
- Developer (Nyall Dawson / North Road?)
- RepComm chair (Natalie McNaught)

# Application
| **#** | **Title** | **Description** | **Success Criteria** | **Priority** |
| --- | --- | --- | --- | --- |
| A1 | Multi-Window functionality | Multiple maps at same time different scales different info… Purpose of each? | Able to see multiple windows at different scales showing different layers and the effects of each change in context | H |
| A2 | API Interaction | Interaction with Stats API for population statistics | API data can be transferred on the fly to recalculate population statistics | H |
| A3 | | When shift population from one electorate to another, must show populations of affected electorates, and percentages | | |
| A4 | | Send scenario through API to Stats | | |
| A5 | | Take API data and store it | | |
| A6 | | Store latest total electorate population and the projections for these, these will be updated when updated API data is available – can be done on the fly if connected to the API | | |
| A7 | | Not depend on API – need for offline access and recalculation when required | | |
| A8 | | Must be a way to tell visually which electorate a meshblock is in | | |
| A9 | | Must be a way to dissolve the meshblocks and create the polygon of the electorate, also dissolve the offshore areas out | | |
| A10 | | Ability to tag which meshblocks are “offshore” so we don’t try to use zero-population ones – use Stats categorisation if there is one (legal ones need complete electorate, final and consultation maps need it, but other maps don’t) | | |
| A11 | | Basic layer control – scale management and override / off/on easily | | |
| A12 | | Legend on-screen | | |
| A13 | | Contextual information including layer sets (TA data etc) | | |

# Business
| **#** | **Title** | **Description** | **Success Criteria** | **Priority** |
| --- | --- | --- | --- | --- |
| B1 | | Visualisation multiple layers | | |
| B2 | | Contextual information | | |
| B3 | | Associate/categorisation or a meshblock to an electorate | | |
| B4 | | Split/Nudge meshblocks | | |
| B5 | | Naming/Numbering of electorates | | |
| B6 | | Each meshblock can only belong to one electorate | | |
| B7 | | Ability to Split/Nudge meshblocks to put them into separate electorates | | |
| B8 | | Utilise the spatial interface to move meshblocks from one electorate to another – process to change this and discover the effect on population counts – Source and Target electorates | | |
| B9 | | Scenario Management – functionality to save a scenario, create new scenarios and go back top previous scenarios – branching, creating, saving, active scenario, going back to select a different one. At least ten scenarios? (Check number from last time) | | |
| B10 | | North Island, South Island and Maori electorates – should we treat each separately? Need to make maps of all NZ etc. later | | |
| B11 | | Pick target and source electorate for selected meshblocks, send all of them at once, and knowing which electorate is which | | |
| B12 | | Undo facility – multiple levels of undo | | |
| B13 | | Tests to be run – check areas are contiguous (a few aren’t) | | |
| B14 | | Outputs of scenarios – output the boundaries with names, pre-populate with Current Name and Proposed Name if they are changed | | |
| B15 | | Produce mini-maps output for SG reports showing where boundary was and where it’s going to | | |
| B16 | | Variation / chloropleth maps to show changes in population | | |
| B17 | | Possibly need to identify changed areas – overlay old electorates with new electorates, show where change has occurred | | |
| B18 | | Possibility for mapping of objections… | | |
| B19 | | | | |
| B20 | | | | |
| B21 | | | | |
| B22 | | | | |
