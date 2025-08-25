
# 💘 ER Model & Relationships  

## 2.1 💎 **Tables, Rows and Columns**   

🔹️ Table structure (relation) 
* A **table** (or relation) represents a collection of **entities**
* **Rows** represent records and **columns** represent **attributes**  
Each row is a lover, each column is a characteristic

```sql
CREATE TABLE Lovers (
  lover_id INT PRIMARY KEY,
  name VARCHAR(50),
  age INT,
  favorite_flower VARCHAR(50)
);
```

🔹️ Data Types of Columns  
**Numeric Types** 🔢  
* **INT / INTEGER** : Whole numbers (positive or negative)  
  Ex : `25`, `-100`
* **SMALLINT** : Smaller range of integers (uses less storage)  
* **BIGINT** : Larger range of integers  
* **DECIMAL(p,s) / NUMERIC(p,s)**: Fixed-point numbers with precision (p = total digits, s = digits after decimal)  
  Ex : `DECIMAL(5,2)` can store `123.45`
* **FLOAT / REAL / DOUBLE** : Approximate values with decimals (used for scientific calculations, less precise)  

**Character/String Types** ✍️  
* **CHAR(n)** : Fixed-length string. If shorter, it’s padded with spaces  
  Ex : `CHAR(5)` → `"Hi   "`  
* **VARCHAR(n)** : Variable-length string, up to `n` characters  
  Ex : `VARCHAR(50)` → `"Hello"`  
* **TEXT** : Long text (length depends on DBMS)  

**Date & Time Types** ⏳  
* **DATE** : Stores a calendar date (`YYYY-MM-DD`)  
  Ex : `2025-08-25`  
* **TIME**: Stores a time of day (`HH:MM:SS`)  
  Ex : `14:35:59`  
* **DATETIME / TIMESTAMP** : Stores both date and time  
  Ex : `2025-08-25 14:35:59`
* **INTERVAL** : Represents a time span  
  Ex : `INTERVAL '2 days'`  

**Boolean Type**
* **BOOLEAN** : Stores `TRUE`, `FALSE` or sometimes `NULL`

**Binary Types**
* **BLOB (Binary Large Object)** : Used for images, videos or files
* **BINARY / VARBINARY** : Stores binary data (raw bytes)

**Special Types (DBMS-specific)**
* **UUID** : Universally Unique Identifier (ex : `550e8400-e29b-41d4-a716-446655440000`)
* **JSON / JSONB** : Stores structured JSON data
* **XML** : Stores XML documents
* **GEOMETRY / POINT** : Spatial data types (GIS)

| Category      | Data Types                  | Example            |
| ------------- | --------------------------- | ------------------ |
| **Numeric**   | INT, BIGINT, DECIMAL, FLOAT | `123`, `45.67`     |
| **String**    | CHAR, VARCHAR, TEXT         | `"Hello"`          |
| **Date/Time** | DATE, TIME, TIMESTAMP       | `2025-08-25 14:35` |
| **Boolean**   | BOOLEAN                     | `TRUE`             |
| **Binary**    | BLOB, VARBINARY             | Image bytes        |
| **Special**   | UUID, JSON, XML, GEOMETRY   | `{ "id":1 }`       |

👉 Use **INT** for numbers, **VARCHAR** for text, **DATE** for dates and **BOOLEAN** for yes/no  
👉 For more complex cases, use **DECIMAL** (precision), **BLOB** (files) or **JSON** (structured data)

🔹️ Schema vs Instance (*plan vs reality*)  
**Schema** (The Blueprint 🏛️)  
The schema is the **overall design or structure** of the DB   
Describes **what the DB should contain** : tables, columns, attributes, relationships, constraints   
Static → it doesn’t change frequently  
 
The schema is the **plan of the relationship**, the vision of what it should look like : *“We will share a home, a routine and a future”*

**Instance** (The Snapshot 📸)  
An instance is the **actual data stored** in the DB at a specific point in time  
It shows the **real state** of the schema with concrete values    
Dynamic → it changes as data is inserted, updated or deleted  

Ex : At this moment, the **Lovers** table might have :
  ```
  (1, Younes, 2025, Marketing)
  (2, Hedi, 2025, Hustling)
  ```
Tomorrow, new rows may be added, changing the instance
The instance is the **day-to-day reality** of the relationship

| Concept      | Definition                             | Static/Dynamic | Analogy          |
| ------------ | -------------------------------------- | -------------- | ---------------- |
| **Schema**   | The design / structure of the DB       | Static         | The plan         |
| **Instance** | The actual data at a given time        | Dynamic        | The reality      |


## 2.2 💎 **Primary & Foreign Keys,** ***The one & only*** 🗝️     

🔹️ **Primary 🗝️** (PK), *the one who makes you unique*    
A **PK** is an unique identifier for a row

```sql
lover_id INT PRIMARY KEY
```

🔹️ **Foreign 🗝️** (FK), *link that ties you to another*  
A **FK** is an attribute linking to a **PK** in another table  
EX : This FK links gifts to their recipients, a bond between entities

```sql
CREATE TABLE Gifts (
  gift_id INT PRIMARY KEY,
  lover_id INT,
  gift_name VARCHAR(50),
  FOREIGN KEY (lover_id) REFERENCES Lovers(lover_id)
);
```

🔹️ **Referential integrity**, *never breaking the trust*  
A **referential integrity** is a set of rules in a relational DB that **ensures relationships between tables remain consistent**  

A **FK** in one table must match an existing **PK** in another table, or be `NULL` (if allowed)  
You cannot insert, update or delete data in a way that breaks this connection  

Why it matters ?
* Prevents **orphan records** (ex : `an_amour` pointing to a `lover_id` who doesn’t exist)
* Maintains **trustworthy data**, where every relationship is reliable
* Guarantees that the DB reflects **real-world consistency**  
👉 Every relationship in the DB is real, consistent and cannot be broken carelessly

**Lovers (Parent table)**

```sql
lover_id (PK)
```

**An_Amour (Child table)**

```sql
an_amour_id
lover_id (FK → Lovers.lover_id)
```

✅ If `lover_id = 69` exists in **Lovers**, you can create an_amour with `lover_id = 69`  
❌ If you try to insert an_amour with `lover_id = 99` (nonexistent), the DB will reject it  


## 2.3 💎 **Integrity Constraints,** ***Rules of engagement***  
**Constraint :** A rule enforced on data to maintain integrity and consistency  

 🔹️ **NOT NULL** : *no ghosting allowed* 👻  
Columns that must have a value ; cannot leave a lover empty
 
 🔹️ **UNIQUE** : *total exclusivity*  
Certain traits (like email) must be one-of-a-kind  
 
 🔹️ **CHECK** : *no deal-breakers allowed*  
Enforces rules so only eligible lovers are allowed

```sql
Age INT CHECK (Age >= 18)
```

 🔹️ **DEFAULT** : *the “usual habits” of the relationship*  
Sets default values for new entries → predictable behavior  

```sql
Status VARCHAR(20) DEFAULT 'Single'
```

## 2.4 💎 **Normalization and Denormalization**     

 🔹 Objectives of **Normalization**  
Avoid duplicate data, reduce inconsistencies and make relationships easier to maintain

 🔹️ Normal Forms : 1NF, 2NF, 3NF

| Normal Form | Definition                                                         |
| ----------- | ------------------------------------------------------------------ | 
| **1NF**     | Each column contains atomic values ; no repeating groups           |
| **2NF**     | In 1NF ; all non-key attributes fully depend on the PK             |
| **3NF**     | In 2NF ; no non-key attribute depends on another non-key attribute |

🔹️ When and Why to **Denormalize**  
Sometimes for **performance**, tables are combined → faster queries at the cost of **redundancy**


## 2.5 💎 **Attributes, Relationships & more,** ***The little things that matter***  

 🔹️ **Attributes**, *those charming little quirks like `eye_color`, `humor`, `height`, `income` ... that make each entity unique*  
Every **entity** has **attributes**. Querying feelings like :  
 
```sql
SELECT *
FROM soulmate
WHERE income >= 100000
AND height >= 180
AND eye_color = 'green'
ORDER BY kindness DESC;
````

 🔹️ **Relationships & Cardinalities**, *one-to-one, one-to-many, many-to-many... the many ways love can connect us*  
**Cardinality :** Number of entities involved in a relationship (1:1, 1:N, M:N)
* **One-to-One** (1:1) → exclusivity, very romantic and rare
* **One-to-Many** (1:N) → generosity, one heart spreads love to many
* **Many-to-Many** (M:N) → social dance, multiple connections intertwine

🔹️ Mapping **ER Diagrams** to Relational Schema : *turning love stories into a solid DB plan*   
**ER Diagram :** Visual map of entities, attributes and relationships in a DB → convert to tables and keys  
Ensures **consistent, structured and queryable data**  


