# Database usage guide

Includes 3 different areas:
- [Node properties](https://github.com/ProjectCED/CED-LLM/wiki/Database-Usage-guide#node-properties) for making sure there won't be typos elsewhere relating to property names.
- [Public functions](https://github.com/ProjectCED/CED-LLM/wiki/Database-Usage-guide#public-functions)
- [Dummy database](https://github.com/ProjectCED/CED-LLM/wiki/Database-Usage-guide#dummy-database). A pre-fills database for quickly testing elsewhere (backend/frontend).

Might be useful to also see [database design](https://github.com/ProjectCED/CED-LLM/wiki/Database-design)

### Node labels:
All ID's being unique.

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
  - ID (internal)
  - NAME
- ResultBlueprint:
  - Stores analysis information that is linked to parent project with relationship (BELONGS_TO).
  - ID (internal)
  - FILENAME (Dataset filename, replaces node usage)
  - RESULT (analysis result string)
  - DATETIME (when node was created, replacement for name)


***

## Node properties
Usage:

`NodeProperties.<node_label>.<property_name>`

Example:

`set_user_settings_property(<id>, NodeProperties.UserSettings.NAME, <new_data>)` for accessing `'name'`-property in UserSettings

Implemented using Enum-library. NodeProperties acts as "parent"-class and all individual node-labels are it's children classes.

***

## Public functions
Database-class implemented as a Singleton. So you can create new Database() at will.

Usage:

`from app.database import Database, NodeProperties

db = Database()
`

### Connections
Directional relationships between (a_id_value)-[rel]->(a_id_value).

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
- On creating UserSettings, it is needed to also give 'user_name' as a parameter.

### Creating/modifying property values

General usage: `set_<node_label>_property(id, property_name, new_data)`

Special cases:
- For Dataset(node) case, there is no property_name parameter.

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

### Get list of nodes
Returns a list from specific node labels: ID and (NAME or DATETIME) depending on which node label.

General usage: `lookup_<node_label>_nodes()`

Special cases:
- For UsedDatasets: `lookup_used_dataset_nodes_used_data_model(parent_node_id)`
- For UsedDataModel: `lookup_used_data_model_nodes_result_blueprint(parent_node_id)`

### Special cases:
- Copy blueprint to used-variant: `copy_to_used_blueprint_node(id)`

### Getting private variable id_type
Not sure if needed. Returns property name used as ID.

General usage: `get_<node_label>_id_type()`


***

## Dummy database
Fills database with data to quickly test things in backend/frontend.

Usage:

`from app.database_dummy import DatabaseDummy

DatabaseDummy()
`

To add more things in it. There is guidance in the file: database_dummy.py




