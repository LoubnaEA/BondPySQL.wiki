
## 3.1 **Introduction**   
SQL (**Structured Query Language**) is a programming language used to interact with relational DBs 💌  
Developed in the 1970s to help people communicate with data in a clear, structured way.  
   
Each DBMS has its *accent* :    
- **MySQL**, sweet and fast,  
- **PostgreSQL**, elegant and precise,   
- **SQL Server**, classic and strong.         

Despite differences, the core language, **SQL**, is universal. 

## 3.2 **DDL** (Data Definition Language), Tables & Constraints
🔹️ **CREATE**, making new TABLEs, INDEXes, VIEWs = *building a nest* 🏡  
🔹️ **ALTER**, tweaking the setup as interest evolves = *adapting as love grows* 🌱  
🔹️ **DROP**, sometimes, breaking up cleanly = *breaking up* 💔  
🔹️ Defining CONSTRAINTs, setting boundaries to keep things healthy = *healthy boundaries* 🚧  

```sql
-- Creating the soulmate table with classic romance constraints
CREATE TABLE soulmate (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    income_eur INT CHECK (income_eur >= 0),
    eye_color VARCHAR(20) NOT NULL,
    height_cm INT CHECK (height_cm >= 100),
    kindness INT CHECK (kindness BETWEEN 1 AND 10),
    generosity INT CHECK (generosity BETWEEN 1 AND 10),
    commitment_level INT DEFAULT 5 CHECK (commitment_level BETWEEN 1 AND 10),
    ghosting_history INT DEFAULT 0 CHECK (ghosting_history >= 0),
    UNIQUE (name),
    CHECK (commitment_level >= 3)
);

```
```sql
-- Alter table to add a sarcastic “sarcasm_level” column
ALTER TABLE soulmate
ADD COLUMN sarcasm_level INT DEFAULT 5 CHECK (sarcasm_level BETWEEN 1 AND 10);

```
```sql
-- Dropping the "punctuality" column, who cares about being on time ?
ALTER TABLE soulmate
DROP COLUMN IF EXISTS punctuality;

```

## 3.3 DML (Data Manipulation Language), Flirting with data 🚬🍷  

🔹️ **SELECT**, *asking for what you want*

```sql
-- Looking for a soulmate with high income, green eyes, tall… but kindness ?
SELECT *
FROM soulmate
WHERE income_eur >= 150000
  AND eye_color = 'green'
  AND height_cm >= 180
ORDER BY kindness ASC;  -- We all know kindness is overrated

-- Searching for a partner with perfect job, six-pack abs, model looks... but punctuality ? 
SELECT *
FROM soulmate
WHERE job_stability = 'secure'
  AND fitness_level >= 8
  AND attractiveness >= 9
ORDER BY punctuality DESC;  -- Just kidding, show up whenever !

-- Dream partner must be tall, rich and have perfect smile :D
SELECT *
FROM soulmate
WHERE height_cm >= 185
  AND income_eur >= 200000
  AND dental_health = 'perfect'
ORDER BY punctuality ASC;   -- Better be late, but looking good !

```
🔹️ **INSERT**, *welcoming someone new* (or data rows) 🌟  
```sql
-- INSERT: Adding a new “perfect but emotionally unavailable” candidate
INSERT INTO soulmate (name, income_eur, eye_color, height_cm, kindness, commitment_level)
VALUES ('Leonardo', 300000, 'blue', 185, 2, 3);
```
🔹️ **UPDATE**, *changing details as feelings grow* 🌸 
```sql
-- Update sarcasm for low commitment folks
UPDATE soulmate
SET sarcasm_level = sarcasm_level + 3
WHERE commitment_level < 4;
```
🔹️ **DELETE**, *letting go* 🕊️  
```sql
-- Delete serial ghosters who never apologize
DELETE FROM soulmate
WHERE ghosting_history > 3
  AND commitment_level < 4;

```

## 3.4 DCL (Data Control Language) & TCL (Transaction Control Language) 🤝 Managing permissions & roles  
🔹️ **GRANT** and **REVOKE** : *who’s allowed in your inner circle ?*  
```sql
-- Grant “viewer” role to friends who just want to stalk your love life, no edits allowed  
GRANT SELECT ON soulmate TO friend_viewer;

-- Revoke “admin” rights from that ex who got too curious about your dates  
REVOKE ALL PRIVILEGES ON soulmate FROM ex_admin;

-- Create a role for “trusted confidants” who can update your love data  
CREATE ROLE trusted_confidant;

-- Give them UPDATE permissions but no DELETE !  
GRANT UPDATE ON soulmate TO trusted_confidant;

```
🔹️ **Transactions** : BEGIN, COMMIT, ROLLBACK... 
```sql
BEGIN TRANSACTION;

-- Trying to upgrade commitment level after a romantic apology
UPDATE soulmate
SET commitment_level = 8
WHERE name = 'Rudolph';

-- 😤 *They ghosted again* : rollback the upgrade !
ROLLBACK;

-- Start fresh and commit a new honest commitment
BEGIN TRANSACTION;

UPDATE soulmate
SET commitment_level = 9
WHERE name = 'Rudolph';

COMMIT;

```

### SQL Commands, Definitions
**`CREATE`** define and create a new DB object, such as a table, view, or index.  
It establishes the structure where data can be stored and enforces any constraints defined at creation.  
**`ALTER`** modify the structure of an existing DB object.  
This can include adding or removing columns, changing data types, or updating constraints, without affecting the existing data.  
**`DROP`** remove a DB object entirely.  
This includes deleting all data contained within the object and the action is permanent.  
**`SELECT`** retrieve data from one or more tables.   
It allows filtering, sorting and specifying the columns to return, enabling users to query the DB for specific information.  
**`INSERT`** add new rows to a table.  
All constraints and data types defined in the table must be respected to maintain data integrity.  
**`UPDATE`** modify existing rows in a table.  
It allows changing one or more columns for rows that meet a specified condition.  
**`DELETE`** remove rows from a table.   
Only the data is deleted, while the table structure remains intact.  
**`GRANT`** provide specific privileges to users or roles.  
These privileges control access to DB objects and define what actions a user can perform.  
**`REVOKE`** remove previously granted privileges from users or roles, restricting their ability to perform certain actions on DB objects.  
**BEGIN** / **COMMIT** / **ROLLBACK**, These commands are used to manage transactions.  
**`BEGIN`** starts a new transaction, grouping a set of operations into a single unit.    
**`COMMIT`** permanently saves all changes made within the transaction.    
**`ROLLBACK`** undoes all changes made since the transaction began, ensuring data consistency and reliability.  

### In short

| Command                              | Category              | Purpose                                |  
|--------------------------------------|-----------------------|----------------------------------------|  
| **CREATE**                           | **Data Definition Language**  | Build new tables or database objects   |  
| **ALTER**                            | DDL                   | Modify table structure                 | 
| **DROP**                             | DDL                   | Remove tables or DBs                   |  
| **SELECT**                           | **Data Manipulation Language** | Query and view data                    |  
| **INSERT**                           | DML                   | Add new rows                           |   
| **UPDATE**                           | DML                   | Modify existing rows                   |   
| **DELETE**                           | DML                   | Remove rows                            |   
| **GRANT**                            | **Data Control Language**      | Give permissions                       |   
| **REVOKE**                           | DCL                   | Remove permissions                     |  
| **BEGIN** / **COMMIT** / **ROLLBACK**   | **Transaction Control Language**  | Execute safe grouped changes           |   

