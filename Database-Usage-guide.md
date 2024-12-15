# Database usage guide

# WARNING: refactored public functions [#161](https://github.com/ProjectCED/CED-LLM/pull/161), but old functions still work


Includes 3 different areas:
- [Enums](https://github.com/ProjectCED/CED-LLM/wiki/Database-Usage-guide#enums) for making sure there won't be typos elsewhere relating to property names.
- [Public functions](https://github.com/ProjectCED/CED-LLM/wiki/Database-Usage-guide#public-functions)
- [Dummy database](https://github.com/ProjectCED/CED-LLM/wiki/Database-Usage-guide#dummy-database). A pre-fills database for quickly testing elsewhere (backend/frontend).

Might be useful to also see [database design](https://github.com/ProjectCED/CED-LLM/wiki/Database-design)

### Enums:
```
class NodeLabels(Enum):
    """
    All allowed node labels and their id variable name.
    """
    GLOBAL_SETTINGS = ("GlobalSettings", 'id')
    USER_SETTINGS = ("UserSettings", 'id')
    BLUEPRINT = ("Blueprint", 'id')
    PROJECT = ("Project", 'id')
    RESULT_BLUEPRINT = ("ResultBlueprint", 'id')
    USED_BLUEPRINT = ("UsedBlueprint", 'id')
```



### Node Properties:
All nodes include unit-testing related enums TEST_PASS and TEST_FAIL.

Work in progress, this might be outdated as new properties can be added at any time.

- GlobalSettings
  - Stores possible settings related to program.
  - 'name' as ID which has a static value 'Global'. Only one node of this kind.
- UserSettings:
  - Stores individual user settings.
  - 'user_name' as ID
  - NAME
- Blueprint:
  - Stores first stage analysis information.
  - ID (internal)
  - NAME
  - DESCRIPTION
  - QUESTIONS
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
Directional relationships between (A)-[RELATIONSHIP]->(B).

Function name acts as restriction for typos.

- `connect_result_blueprint_to_project(a, b)`
- `connect_used_blueprint_to_result_blueprint(a, b)`
- `connect_blueprint_to_user_settings(a, b)`
- `connect_project_to_user_settings(a, b)`

### Adding new nodes
Adds empty node to database and returns it's ID.

General usage: `add_<node_label>_node()`

Special cases:
- On creating UserSettings, it is needed to also give 'user_name' as a parameter.

### Creating/modifying property values

General usage: `set_<node_label>_property(id, property_name, new_data)`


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


### Special cases:
- Copy blueprint to used-variant: `copy_to_used_blueprint_node(blueprint_id)`
- Copy back used-variant to blueprint: `copy_to_blueprint_node(used_blueprint_id)`

### Getting private variable id_type
Not sure if needed. Returns property name used as ID.

General usage: `get_<node_label>_id_type()`


***

# Dummy database
Fills database with data to quickly test things in backend/frontend.

Usage:

`from app.database_dummy import DatabaseDummy

DatabaseDummy()
`

To add more things in it. There is guidance in the file: database_dummy.py




