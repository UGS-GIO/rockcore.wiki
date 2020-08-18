# 1. Database Name
UCRC_Database - hosted in AGOL
Live feature service for editing: https://services.arcgis.com/ZzrwjTRez6FJiOq4/arcgis/rest/services/UCRC_Database/FeatureServer

# 2. Schema
Schema document [here](https://docs.google.com/spreadsheets/d/1-SNK5tsQ-2nUGjrVUBQwL-hIU8lcnnAYCQFdxlcSaKg/edit#gid=0). The fields in the database could be reduced - many of them are not used in the application. 

Domains - none existing

Indexes – none existing

Relationship classes: 

**Well_Records related to Inventory**  
* Primary key - UWI, Foreign Key - UWI
* One to many relationship

**Well_Records related to Photographs**
* Primary key - UWI, Foreign Key - UWI
* One to many relationship

# 3. Permissions
The live feature class is editable by anyone its shared with (it’s a private feature class)
The feature class view is not editable

# 4. Workflow
New data is provided via email spreadsheets (xlsx), mostly from Peter. The data is appended to the live feature service in ArcGIS Pro or ArcGIS Online. A descriptive workflow can be accessed [here](https://docs.google.com/document/d/1kY1zvlhX77TNxgnPWpkP0G2-9eoDJK7OS9H6TqBqhwU/edit?usp=sharing). When there is a new large data push, this data should be moved into the energy_min SDE eventually - moving the data will require re-coding of all field names in the application.

# 5. Update Schedule
? - twice a year on average

# 6. Data Services
https://github.com/UGS-GIO/rockcore/wiki/Data---Service-locations

