To be reviewed by:
- Senior Electoral Advisor (Greg Byrom
- Deputy SG (Andelm Haanen)

Other interested parties:
- Developer (Nyall Dawson / North Road?)
- RepComm chair (Natalie McNaught)

User
#	Title	Description	Success criteria	Priority
U1	WMTS 1.0 API	Provide OGC WMTS API for end users.	
Tested in QGIS 2.14LTS/2.18
Test in ArcGIS 10.3/10.4
ArcGIS Pro 1.3
Tested in Openlayers 3.X
Google Javascript Map API
/ul>
M
U2	XYZ Service	Provide a provide developer friendly XYZ service	
Tested in Openlayers 3.X
Tested in Leaflet 1.X
Google Javascript Map API
M
U3	Coverage	Should cover all existing Topo products
NZ Mainland
Chathams Is
Auckland Is
Niue
Campbell Is
Kermadecs
Snares
Tokelau
Antipodes and Bounty Is
Cook Islands Zone 4, Zone 3
Antractica (Ross Sea Shelf)
Overlay with topo extents	M
U4	Appropriate zoom levels	
Provide zoom level 1 to 18 (1:1100) over land/coastal areas
Provide zoom level 1 to 10 (1:577,000) over ocean areas
Tested with curl requests	M
U5	Appropriate zoom levels	
Provide zoom level 1 to 19 (1:500) over land/coastal areas
Provide zoom level 1 to 10 (1:577,000) over ocean areas
Tested with curl requests	D
U6	Projections	Provide the following projections/tilegrids:
Web Mercator EPSG:3857 WebMercator TileGrid Spec
NZTM EPSG:2193 TileGrid Spec
Tested in QGIS compared against current LDS and Eagle WMTS API tile grids for accuracy	M
U13	Licenses	Provide all maps under CC-BY license	Licensing is clear and accessible to all users	M
U14	Documenation	Provide easy to use documenation and code examples to help web developers and analysts use the services	User feedback > 50% +ve	M
U15	HTTPS and HTTP	Provide HTTPS and HTTPS URL protocols	Users can sucessfully connect to both protocols using web and desktop clients without protocol or security errors	M
U16	Update map	Map is updated with once new data is released within:
7 days
1 months
3 months
Map is updated within:
7 days
1 months
3 months

O
D
M
U17	Licence	Provide map services under CC-BY licence	Licence is clearly stated in user documentation	M
U18	Access	Ensure servie is available an an open public internet service that is accessable to both LINZ internal desktops and applications and public end users	Publically available service. Ensure LINZ desktop users can access the service and LINZ web proxy rules are modified to allow access	M
U19	Service status	Page or similar showing tile errors or performance or both	User satisfaction > 50%	D
U20	Landing page(s)	
LINZ logos and style
Overall info
Per map:
Nice Metadata
Links to source data
Preview using leaflet or similar (zoom, geocode etc)/li>
Feedback and contact and help links
User can find information easily	M
Map requirements
#	Title	Description	Success criteria	Priority
M1	Topographic map	Provide topographic style basemap useful for general purpose mapping (e.g. open street map and google "map"). TODO: link to detail	User feedback > 50% +ve	M
M2	Label basemap	Provide label map useful for overlaying on all LINZ basemaps. TODO: link to detail. 	User feedback > 50% +ve	D
M3	Full colour map	Provide full colour 'photographic' style basemap for a rich basemap to use on it's own or with limited overlays. TODO: link to detail.	User feedback > 50% +ve	D
M4	Greyscale map	Provide greyscale basemap suitable for overlaying other data. TODO: link to detail.	User feedback > 50% +ve	D
M5	Aerial Imagery basemap	Provide aerial imagery basemap so users can choose which one they want or even combine with topo map for different zoom levels (LINZmaps users). TODO: link to detail	User feedback > 50% +ve	M
M6	Anatarctic topo map	Provide an Antarctic topo basemap in local projection and web mercator (LINZmaps users) TODO: link to detail.	User feedback > 50% +ve	M
Admin
#	Title	Description	Success criteria	Priority
A1	Import data	Admin can import data from source system (e.g. LDS)	Data imported successfully	M
A2	Design cartography	Advanced cartography tool to design and review cartographic rules for map renderer e.g. Tilemill	Able to design cartography	M
A3	Export tiles	Admin can generate tiles	Tiles can be generated	M
A4	Publish tiles	Admin can publish tiles once generated, to allow us to switch from old version to new version in live environment	can easily publish new tiles and unpublish old tiles in less than 1 minute	D
A5	Alerts	Admin is alerted when:
unusually high use is impacting costs
tiles are corrupted
tiles are completed
web requests are returning errors
Alerts are tested and successfully sent/received	D
A6	Manager use/users	Admin can block a user by IP address	Test blocking a test IP address	M
A7	Analytics	Admin can access basic analytics about the service	Access analytics	D
A8	Identify Users	Get user information (name, email etc), linkable to other cust info		D
A9	Terms and Conditions	Service Terms and Conditions are created	Terms written for:
SLA
LINZ’s Liability
Users Access Obligations
Termination
Abuse
M
Non-functionals
#	Title	Description	Success criteria	Priority
N1	SSL Cert	Use TLS/SSL as certified	https request successful	M
N2	Authentication	Administrators have secure authentication	Low risk as assessed by LINZ IT security	M
N3	Data	
Use only open government data able to be licensed with CC-BY 3+
Use LDS released LINZ data where it is authoritative
More than 70% of layers are sources from LDS and 100% of layers are open government data	M
N4	Tile performance	Tiles requests should be returned
99% in 500ms; 99.9% in 3s
Error rate: 0.10%
Passes performance/error tests	M
N5	Seeding performance	Map tiles seeded within 
7 days 
3 days 
24 hrs	Tiles seeded within 
7 days 
3 days 
24 hrs	
M
D
O
N6	Scalability	Should be scalable to large number of users without excessive cost or degredation in performance	Able to scale to 125M requests per month at a peak of 1M**?** requests per hour without affecting performance	M
N7	Security	Suitable protection against unauthorised access	Given a low risk rating from LINZ IT security	M
N8	Search Engine Optimisation (SEO)	Based on typical user search terms, establish a product landing page with approperiate:
Domain name and URL
Page title
Robots.txt control file
Meta-Description
links to existing LDS and LINZ mapping pages with existing high search rank
User can easily find the product in Google with common web mapping serach terms. e.g NZ Map, NZ web map, NZ Web Map API	M
Out of Scope
Dynamically rendered maps
Vector tiles
World domination
Prioritisation scale
M - Mandatory requirement. The product is not acceptable unless these requirements are satisfied
D - Desirable requirement. Would enhance the product, but the product is not unacceptable if absent. Implement unless the cost is too high or the timeframe can not be met.
O - Optional requirement. Product functions that may or may not be worthwhile
