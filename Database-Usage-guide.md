# Database usage guide

Includes 3 different areas:
- Node properties for making sure there won't be typos elsewhere relating to property names.
- Public functions
- Dummy database. A pre-filled database for quickly testing elsewhere (backend/frontend).

### Node labels:
All ID's being unique
All nodes include unit-testing related enums TEST_PASS and TEST_FAIL.
Work in progress, this might be outdated as new properties can be added at any time.

- GlobalSettings
  - Stores possible settings related to program.
  - 'name' as ID which has a static value 'Global'. Only one node of this kind.
- UserSettings:
  - Stores individual user settings.
  - ID as 'user_name'
  - NAME as 'name'
- Dataset:
  - Stores file name of the dataset used for various steps. 
  - Currently might only contain one property ('file_name'), so using enum wouldn't be needed
  - Could also just be included as a string on it's "parent" node.
  - ID (internal)
- DataModel:
  - Stores classification information.
  - ID (internal)
  - NAME
  - NODE_LABELS
  - RELATIONSHIP_TYPES
- Blueprint:
  - Stores first stage analysis information.
  - ID (internal)
  - NAME
  - DESCRIPTION
  - QUESTIONS
- AnalyzeModel:
  - Further analysis information
  - NAME
  - KEYWORDS
- Project:
  - Stores information about one project.
  - Contains information about results that has been analysed in it as relationship (BELONGS_TO).
  - NAME
- ResultBlueprint:
  - Stores analysis information that is linked to parent project with relationship (BELONGS_TO).
  - FILENAME (Dataset filename, replaces node usage)
  - RESULT (analysis result string)
  - DATETIME (when node was created, replacement for name)


***

## Node properties
Usage:
`NodeProperties.<node_label>.<property_name>`
Example:
`NodeProperties.UserSettings.NAME` for accessing `'name'`-property in UserSettings

Implemented using Enum-library. NodeProperties acts as "parent"-class and all individual node-labels are it's children classes.

***

## Public functions
Usage:
`from app.database import Database, NodeProperties`

### Connections
Directional relationships between (a_id_value)-[rel]->(a_id_value)
Function name acts as restriction for typos.

- `connect_dataset_to_data_model(a, b)`
- `connect_dataset_to_analyze_model(a, b)`
- `connect_dataset_to_project(a, b)`
- `connect_result_blueprint_to_project(a, b)`
- `connect_used_blueprint_to_result_blueprint(a, b)`

### Adding new nodes
Adds empty node to database and returns it's ID.

General usage: `add_<node_label>_node()`

Special cases:
- On creating UserSettings, it is needed to also give 'user_name' as parameter.

### Creating/modifying property values

General usage: `set_<node_label>_property(id, new_data)`

### Removing property value
This also removes property (the "property_name" part)

General usage: `remove_<node_label>_property(id, property_name)`

### Get property value
Get specific property value from some node

General usage: `lookup_<node_label>_property(id, property_name)`

### Delete node
On the background there can be 2 things happening:
- Node just deletes itself (example: blueprint)
- Node deletes itself and also connected nodes. (example: project deletes all results)

General usage: `delete_<node_label>(id)`

### Getting private variable id_type
Not sure if needed. Returns property name used as ID.
General usage: `get_<node_label>_id_type()`






