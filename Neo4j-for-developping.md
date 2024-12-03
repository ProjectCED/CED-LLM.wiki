# Standalone docker database
- Go uncomment "ports:" back for neo4j in docker-compose.yml (7474 and 7687)
- Use the following to start the neo4j only `docker-compose up neo4j --build`. More details for docker-compose usage in [here](https://github.com/ProjectCED/CED-LLM/wiki/Launching-project-through-docker).
- Be sure to have matching credentials between .env and docker-compose.yml for neo4j
- You can now access the database from app through localhost:7687
- Manage the database from browser through localhost:7474 (Neo4j browser style).

Notes: Because this is a community version, it has more limited features like user access.

# Installing official Neo4j app

https://neo4j.com/deployment-center/

Install can be done in 3 ways, but one way is the easiest to get started without much hassle:

Neo4j Desktop app (be sure to choose correct OS):
- Requires a phone number to download
- Put "Tampere University" as company
- They give an activation code to register the product, but this is optional. I skipped this (asked when starting the program for the first time).

## First launch
- Neo4j Desktop automatically creates the movie-example, you can use this (`debug_clear_all()` or `MATCH (n) DETACH DELETE n` ) or start a new project.

- New project:

![image](https://github.com/user-attachments/assets/293652a9-f386-4060-9b11-df858791b54d)

- Add Local DBMS:

![image](https://github.com/user-attachments/assets/b3bb6b65-7970-4ba9-b7fc-ac05040afd0c)

- Just to be save, name this 'neo4j'. Password can be anything (not .dev related).

![image](https://github.com/user-attachments/assets/9d298edf-31fc-4bc1-9d1d-c08c33a3d430)


- Start database:

![image](https://github.com/user-attachments/assets/0087b088-3b16-40fd-972a-71560ea1c538)

- If it's stuck on "fetching..." our application might not get connection to work, naming it 'neo4j' seemed to solve it for me.

- Press open to launch Neo4j Browser on the database.

![image](https://github.com/user-attachments/assets/e5e4a151-e29a-4d89-9157-dfe63e7578cc)

- At top left, click DB-icon. Then choose 'server user add'

![image](https://github.com/user-attachments/assets/441bdad7-5c2c-4bf5-a718-e09be801c138)

- Make a new user (**these credentials go to .env -file**) and be sure to give it 'admin'-role.

![image](https://github.com/user-attachments/assets/c4e279f5-69c1-4382-855b-8f3b9491b2ec)

## Installing plugins (APOC)
- Clicking on database name -bar (neo4j 5.20.0 active...) will pop up Plugins on the side. Choose to install APOC.

![image](https://github.com/user-attachments/assets/d2bcd99f-ee0b-4778-a63c-87f16e9ea299)



## Important

- If database is active before running `flask run`, you will get this

![image](https://github.com/user-attachments/assets/4d681468-9b10-4a13-9bd9-b9894aed5f55)


- This can be solved by stopping database, then `flask run`, then start database. Neo4j desktop will fix itself out of the conflict.

![image](https://github.com/user-attachments/assets/cdb9f6db-bf10-413e-8c8e-b298b7cc609e)

- After this it's fine to start them in what ever order.


## Useful stuff in Neo4j Browser

Write these querys at top one at a time to add them in favorite list:
- `MATCH (n) DETACH DELETE n`   (delete everything)
- `MATCH (n) RETURN n`   (show everything)

After running the command press star to add it to favorite list

![image](https://github.com/user-attachments/assets/0d538c76-38ff-4f2a-aeea-129e2c083c7b)

## Logs location

![image](https://github.com/user-attachments/assets/8ac7cf14-ada4-4dfe-9122-bab9ff3a0d1f)

## Bloom

Bloom is a graphical version of Neo4j Browser. Doesn't need to know cypher query language to use. Had some problems launching it at some times, restarting program/database seemed to work... (maybe)

![image](https://github.com/user-attachments/assets/bdef54de-3648-475a-87af-4f5221a02d41)

