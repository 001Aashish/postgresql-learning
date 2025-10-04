# Understanding the Relational Model and PostgreSQL Basics

As I moved forward in my journey, I wanted to understand the foundation of relational databases. Almost everything in PostgreSQL is built on the **Relational Model**, which was introduced by E.F. Codd in 1970. This model is still the backbone of most modern database systems.

---

## The Relational Model — Core Ideas
At its heart, the relational model is about representing data in **tables** (called relations).  

- Data is stored in relations (tables).  
- Each relation has **tuples** (rows) and **attributes** (columns).  
- It is based on **set theory** and **predicate logic**.  

| Concept            | Description                          | Example                                   |
|--------------------|--------------------------------------|-------------------------------------------|
| Table (Relation)   | Structured data container            | `Student`                                 |
| Attribute (Column) | Field in a table                     | `name`, `age`                             |
| Tuple (Row)        | Single record                        | `(101, 'Aashish', 'A')`                   |
| Relation Schema    | Table structure definition           | `Student(student_id INT, name TEXT, …)`   |
| Degree             | Number of attributes                 | 3 (in Student table)                      |
| Cardinality        | Number of tuples                     | 100 rows                                  |
| Relation Instance  | Current data in the table            | All rows at a given time                  |
| Relation Key       | Unique identifier for tuples         | `student_id`                              |
| Attribute Domain   | Valid values for an attribute        | Grades: {A, B, C, D, F}                   |

---

## Keys in the Relational Model
Keys are what keep data unique and connected. They ensure integrity and relationships between tables. I grouped them into three categories to make them easier to remember.

### 1. Identity & Uniqueness Keys — *“Who are you?”*
- **Super Key**: Any set of attributes that uniquely identify a row.  
- **Candidate Key**: Minimal super key (no extra attributes).  
- **Primary Key**: The chosen candidate key for main identification (unique & not null).  
- **Alternate Key**: Candidate keys not chosen as primary.  
- **Surrogate Key**: Artificial key (like an auto‑increment ID).  

### 2. Relationship Key — *“Where do you belong?”*
- **Foreign Key**: Attribute in one table that refers to a primary key in another.  

### 3. Structural Keys — *“How are you built?”*
- **Composite Key**: Made of two or more attributes from the same table.  
- **Compound Key**: Composite key that includes attributes from different domains.  

**Mnemonic to remember**:  
- *SCPAFS* → Super, Candidate, Primary, Alternate, Foreign, Surrogate → “Some Clever People Always Find Solutions.”  
- *CC* → Composite, Compound → “Complex Combinations.”  

---

## PostgreSQL as a Database Server
One thing I had to clarify for myself: **PostgreSQL is both the database engine and the server process**.  

- The **server process** (`postgres`) listens for connections on port 5432.  
- The **engine** is what parses SQL, executes queries, manages storage, and ensures ACID compliance.  

So when I say “PostgreSQL server,” I mean the software that accepts client connections, processes queries, and manages data.

---

## Setting Up psql and PATH
To use `psql` from anywhere in the terminal, I had to add it to my PATH.  

1. Locate `psql.exe` in:  
C:\Program Files\PostgreSQL\<version>\bin
2. Add this path to **System Environment Variables → Path**.  
3. Restart CMD and verify with:  
```bash
psql --version

## Roles and Login Behavior
By default, PostgreSQL tries to connect using the OS username as both the role and the database name.

If no -U is specified, psql assumes the OS username.
Example error:
FATAL: database "Learning" does not exist
This happens when the role exists but no matching database is created.

Fix options:

1.Create a matching database:
CREATE DATABASE "Learning" OWNER "Learning";

2.Or connect explicitly to an existing database:
psql -U Learning -d postgres

## Role Management Commands
Some useful commands I practiced: 
1.List all roles:  \du
2.Create a role with login:  CREATE ROLE "username" WITH LOGIN PASSWORD 'password';
3.Change password:  ALTER ROLE "username" WITH PASSWORD 'new_password';
4.Drop a role:  DROP ROLE "username";
5.Best practice (role + matching DB): 
CREATE ROLE "username" WITH LOGIN PASSWORD 'password';
CREATE DATABASE "username" OWNER "username";

## Notes:

Always use -U when logging in with a role different from your OS username.

Creating a database with the same name as the role makes logins smoother.

Use \du to inspect roles and privileges.

For remote access, configure postgresql.conf, pg_hba.conf, and firewall rules.

## Step‑by‑Step Role Management
1.Create the Role (User)
CREATE ROLE "username" WITH LOGIN PASSWORD 'strong_password';
2.Create the Matching Database
CREATE DATABASE "username" OWNER "username";
This ensures the user owns the database and can manage objects without extra grants.
3.Grant Privileges (Optional)
ALTER ROLE "username" CREATEDB;
ALTER ROLE "username" CREATEROLE;
ALTER ROLE "username" SUPERUSER;
GRANT ALL PRIVILEGES ON DATABASE target_db TO "username";
4.Login 
psql -U username
Connects to the database with the same name as the role.

Prompts for the password.

To connect to another database:
psql -U username -d other_db

Reflection
This part of my journey helped me connect the theory of the relational model with the practical side of PostgreSQL. Understanding keys gave me clarity on how data stays unique and connected, while working with roles and databases showed me how PostgreSQL enforces structure and security.

It feels like I’m not just learning commands — I’m learning how to think like a database engineer.