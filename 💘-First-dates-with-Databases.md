
Choosing the right DBMS and model is like finding the right match : some love is structured, some is free, some is long-distance and some is distributed across the globe.

## 1.1 💎 Laying the Foundation for a Strong Relationship

### 🔹️ **What is a DB?**  
A **Database (DB)** is an structured collection of data stored electronically, designed for quick access, management and updating  
Ex : A contact list in your phone is a small DB, each entry has a name, number, email  
A **Table** is a collection of related data organized in rows and columns   
Each **row** = a horizontal line in a table that represents a unique record       
Each **column** = a charming detail about someone (name, age, ...)   

```sql
Table Lovers:
| ID | Name   | Age | Status   | Income (€) | Bodycount |
| 1  | Romeo  | 16  | Single   | 1500       | 1         | ← row 1
| 2  | Juliet | 14  | Single   | 2000       | 1         | ← row 2
```

### 🔹 **Types of Data**
* **Structured :** Fits neatly into tables, organized in rows and columns (SQL-friendly)
* **Semi-structured :** With some organization but no strict schema (JSON, XML)
* **Unstructured :** With no pre-defined format (text, images, videos)

### 🔹 **Database Systems** vs **File Systems**
* **File System** : Data stored in plain files (ex : Excel sheet, text files) → chaotic 😅  
No efficient search, no relationships between files  
* **DBMS (Database System)** : Adds indexing, querying, transactions and relationships between data  
Ex : Searching “all soulmates older than 21” in 1 million rows  
     In a file → slow (manual scan). In a DB → fast (indexed search)  

### 🔹 **The Language of Love (DB Edition)**  
* **Database** : Collection of data = your ❤️  
* **DBMS (Database Management System)** : Software that manages databases and allows interaction with the data  
= the cupid who manages everything 🏹  
* **Schema** 🏛️ : Structure describing how data is organized (tables, columns, types).  
Ex : *Users(id INT, name VARCHAR)*   
* **Instance** 📸 : The actual data stored in the DB at a given moment.  
Ex : Row → *(1, "Adam")*  

### 🔹 **Available Models**
* **Relational** : Tables with rows/columns, relationships via keys (most popular)  
→ classical love, couples connected by primary/foreign keys 👫
* **Hierarchical** : Tree-like structure (like folders in Windows). Ex : XML data with nested tags  
→ family love, parent-child relationships 👨‍👩‍👧  
* **Network** : Graph of interconnected records (used before relational became standard)  
→ complex love, many intertwined connections 💞

### 🔹 **Benefits of Using Databases**  
* Fast data access (thanks to indexing)  
* Data consistency & integrity (rules, constraints)  
* Security (permissions, encryption)  
* Scalability (can grow with your needs)  
* Multi-user access (many people can query simultaneously)  


## 1.2 💎 Finding the One That Fits Your Style (Types of Databases)

### 🔹 **Relational Databases,** ***Structured Love***  
* Store data in tables (**rows** = records, **columns** = attributes)  
* Use **SQL** for queries  
* Relationships defined by **keys**    
Ex : MySQL, PostgreSQL, Oracle  
Query : `SELECT name FROM soulmate WHERE age > 24;`  

### 🔹 **NoSQL Databases,** ***Free Love***  
Designed for flexible, high-scale storage  
* **Key-Value** : Simple pairs (ex : Redis)  
* **Document** : JSON-like docs (ex : MongoDB)  
* **Column** : Columns stored separately for analytics (ex : Cassandra)  
* **Graph** : Relationships first (ex : Neo4j for social networks)  

### 🔹 **NewSQL & Distributed Databases,** ***Technical Polyamory***  
Combine SQL structure with NoSQL scalability  
Designed for distributed systems (multiple servers)  
Ex : Google Spanner, CockroachDB  
     They allow you to run SQL queries **worldwide** across data centers

### 🔹 **Embedded Databases,** ***Love to-go***  
Small DBs built into apps, no external server  
Ex : SQLite (used in mobile apps like WhatsApp for local storage)  

### 🔹 **Cloud Databases & DBaaS,** ***Long-distance Love That Works***  
Managed DB services hosted on the cloud 🌥️ accessible anywhere  
Pay-as-you-go, no server maintenance  
Ex : AWS RDS, Azure SQL Database  

* **NoSQL :** Non-relational DB designed for flexibility and scalability  
* **NewSQL :** Modern SQL databases supporting distributed architecture and ACID  
* **DBaaS :** DB provided as a managed service in the cloud 🌥️  


## 1.3 💎 Your Data’s Matchmaker, the DBMS

### 🔹 **Definition and Roles of a DBMS (Database Management Systems)**  
Software that manages databases, allowing : **Storage, retrieval, modification, administration** (security, backups)    
Ex : MySQL DBMS manages the MySQL database  

### 🔹 **Main Components of a DBMS**
* **Storage Engine** 🏡 where the data lives  
* **Query Processor** : Understands and executes SQL  
* **Transaction Manager** : Ensures ACID properties  
* **Metadata Manager** : Manages schema definitions  
Ex : When you `SELECT * FROM soulmates`, the query processor optimizes how to fetch rows

### 🔹 **Types of DBMS**
* **Centralized** : All data in one place (small apps)  
* **Distributed** : Data spread across servers (big systems like Google)  
* **Open Source** : Free *love*, community-driven (PostgreSQL, MySQL)  
* **Commercial** : Paid, enterprise features (Oracle, SQL Server)  


### 🔹 **Key Features of a DBMS**  
A **Database Management System** provides essential features that make data handling reliable, secure and efficient.  
Each feature ensures that the data remains accurate, accessible and protected.  

#### ACID Properties, The Foundation of Reliable Transactions
A set of rules that ensure reliable, safe and consistent data management even in complex systems.
- **Atomicity**, All or nothing    
  Every transaction is treated as a single unit.  
  If one part fails, the entire transaction is rolled back.  
- **Consistency**, Data must stay valid  
  After each transaction, the DB must remain in a valid state, respecting all rules and constraints.  
  **Ex** : You can’t insert a record with a negative age if the schema forbids it.
- **Isolation**, No conflicts between users  
  When multiple users modify data at the same time, their transactions don’t interfere.  
- **Durability**, Data survives crashes  
  Once a transaction is completed, it remains saved even after a system failure.  
 
#### **Scalability**, Growing Without Breaking  
Scalability means the DBMS can handle increasing amounts of data, users or requests without losing performance.  
- **Vertical scaling** : Add more power to a single server (CPU, RAM).  
- **Horizontal scaling** : Add more servers and distribute the data across them.  

#### **Security** 🔐 Protecting Your Data    
A DBMS provides mechanisms to keep data safe from unauthorized access.
- **Authentication** : Confirms who you are (username and password).  
- **Authorization** : Controls what actions you can perform (read, write, delete).  
- **Encryption** : Converts data into a secure format unreadable without a key.

#### **Backup & Recovery**, Saving You from Disaster
Failures can happen. A DBMS must be able to **restore lost or corrupted data**.  
- **Backup** : Creates periodic copies of the DB.  
- **Recovery** : Restores the DB from the last valid backup.  
**Ex** : If a server fails overnight, the DBMS reloads the most recent backup to prevent permanent data loss.


### 🔹 **Popular DBMS Players** 🏆  
* **PostgreSQL** : Advanced open-source, great for complex queries.  
* **MySQL** : Widely used, especially for web apps.  
* **Oracle DB** : Enterprise-level, very powerful (but costly).  
* **SQL Server** : Microsoft’s solution, well integrated with Windows ecosystem.  

