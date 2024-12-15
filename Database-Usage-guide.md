# Database usage guide

Database-class implemented as a Singleton. So you can create new Database() at will.

Includes 3 different areas:
- [Enums](https://github.com/ProjectCED/CED-LLM/wiki/Database-Usage-guide#enums) for making sure there won't be typos elsewhere relating to property names.
- [Public functions](https://github.com/ProjectCED/CED-LLM/wiki/Database-Usage-guide#public-functions)
- [Dummy database](https://github.com/ProjectCED/CED-LLM/wiki/Database-Usage-guide#dummy-database). A pre-fills database for quickly testing elsewhere (backend/frontend).

Might be useful to also see [database design](https://github.com/ProjectCED/CED-LLM/wiki/Database-design)

### Enums:

## Node Labels
All allowed node labels and their id variable name.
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

    def __init__(self, label, id):
        self.label = label
        self.id = id
```

## Node Relationships:
 All allowed relationships.
```
class _NodeRelationships(Enum):
    RESULT_BLUEPRINT_TO_PROJECT = (NodeLabels.RESULT_BLUEPRINT, NodeLabels.PROJECT, "BELONGS_TO")
    USED_BLUEPRINT_TO_RESULT_BLUEPRINT = (NodeLabels.USED_BLUEPRINT, NodeLabels.RESULT_BLUEPRINT, "USED_IN_ANALYSIS")
    PROJECT_TO_USER_SETTINGS = (NodeLabels.PROJECT, NodeLabels.USER_SETTINGS, "OWNED_BY")
    BLUEPRINT_TO_USER_SETTINGS = (NodeLabels.BLUEPRINT, NodeLabels.USER_SETTINGS, "OWNED_BY")
```


## Node Properties:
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

`set_node_property(<id>, NodeLabels.USER_SETTINGS, NodeProperties.UserSettings.NAME, <new_data>)` for accessing `'name'`-property in UserSettings


## Public functions


Usage:

`from app.database import Database, NodeProperties, NodeLabels

db = Database()
`

### Connections
Directional relationships between (A)-[RELATIONSHIP]->(B).

- `connect_node_to_node(from_id, from_node_label, to_id, to_node_label)`

[Specific](https://github.com/ProjectCED/CED-LLM/wiki/Database-Usage-guide/_edit#node-relationships) combinations enforced.


### Adding new nodes
Adds empty node to database and returns it's ID.

General usage: `add_node(node_label)`

### Creating/modifying property values

General usage: `set_node_property(id, node_label, property_name, new_data)`


### Removing property value
This also removes property (the "property_name" part)

General usage: `remove_node_property(id, node_label, property_name)`

### Get property value
Get specific property value from some node

General usage: `lookup_node_property(id, node_label, property_name)`

### Delete node
On the background there can be 2 things happening:
- Node just deletes itself (example: blueprint)
- Node deletes itself and also connected nodes. (example: project deletes all results)

General usage: `delete_node(id)`

### Get list of nodes
Returns a list from specific node labels: ID and (NAME or DATETIME) depending on which node label.

General usage: `lookup_nodes(node_label)`

Special cases: `lookup_nodes(node_label, parent_node_label, parent_id)`


# Dummy database
Fills database with data to quickly test things in backend/frontend.

Usage:

`from app.database_dummy import DatabaseDummy

DatabaseDummy()
`

To add more things in it. There is guidance in the file: database_dummy.py


