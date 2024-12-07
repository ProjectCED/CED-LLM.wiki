[Version 7](https://github.com/user-attachments/files/18048108/Database.design.v7.pdf)


Changes from [Version 6](https://github.com/user-attachments/files/17691569/Database.design.v6.pdf)
- Added back all the designed elements
- Added colors to specify which components are implemented at what level.
  - Implemented: "fully" implemented
  - Partially implemented: some parts implemented
  - Designed: no implementation

Changes from [Version 5](https://github.com/user-attachments/files/17553647/Database.design.v5.pdf)
- Removed "further analysis" part of the program. (still can see it on the side)
- Added step 1 user right support. Users own projects and blueprints.

Changes from [Version 4](https://github.com/user-attachments/files/17553667/Database.design.v4.pdf):
- Removed relationship (Data-model) -> (Result-Blueprint). Blueprint variant doesn't need to know about data-model.

Notes:
- some attributes might not be on the enum lists (database.py)
- Dataset node currently handled by just having filename on it's parent node. (no Dataset-nodes used yet)



