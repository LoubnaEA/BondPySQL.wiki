Databases aren’t just about storing information. They’re about **exploring, analyzing and connecting data**.    

## 6.1 💎 Aggregate Functions, *Counting the Blessings*
Aggregate functions perform calculations on **multiple rows** and return a single value.  
Common Functions :  
- `COUNT()` → count the number of rows  
- `SUM()` → total of numeric values  
- `AVG()` → average of numeric values  
- `MIN()` → smallest value  
- `MAX()` → largest value  

```sql
SELECT COUNT(*) AS TotalLovers, AVG(Age) AS AverageAge
FROM Lovers;
````

## 6.2 💎 GROUP BY and HAVING Clauses, *Clustering Loved Ones*  
* `GROUP BY` organizes rows into **groups** based on a column.  
* `HAVING` filters groups (like WHERE, but for aggregates).  

```sql
SELECT City, COUNT(*) AS LoversCount
FROM Lovers
GROUP BY City
HAVING COUNT(*) > 2;
```

## 6.3 💎 JOINS – How Couples Form  
Joins combine **rows from two or more tables** based on related columns.    
Types :  
* **INNER JOIN 💑** : Only matching rows in both tables.  
* **LEFT JOIN** : All rows from left table, matched from right if available.  
* **RIGHT JOIN** : All rows from right table, matched from left.  
* **FULL OUTER JOIN 🌍** : All rows from both sides, unmatched included.  
* **CROSS JOIN** : Cartesian product – all possible pairings.  

```sql
SELECT L.Name, E.EventName
FROM Lovers L
INNER JOIN LoverEvents LE ON L.LoverID = LE.LoverID
INNER JOIN Events E ON LE.EventID = E.EventID;
```

## 6.4 💎 *Secrets within Secrets*, Subqueries  
A **subquery** is a query inside another query. It helps uncover hidden insights.  

```sql
SELECT Name
FROM Lovers
WHERE LoverID IN (
    SELECT LoverID
    FROM LoverEvents
    WHERE EventID = 5
);
```
Romantic Analogy 💘 : Secret admirer letters hidden inside group messages, revealed only to the right people.  

## 6.5 💎 Views and Materialized Views, *Rose-Tinted Glasses*
**Views** : Virtual tables based on queries.
They **simplify complex queries** without storing data physically.  
**Materialized Views** : Store the results physically, faster for repeated access.  

```sql
CREATE VIEW ActiveLovers AS
SELECT Name, City
FROM Lovers
WHERE Active = TRUE;
```
Romantic Analogy 💘 : A curated snapshot of your admirers, always keeping your favorite ones in focus.

## 6.6 💎 Window Functions, *Analyzing Love in Motion*
**Window functions** calculate **aggregates across a "window" of rows**, while keeping individual rows visible.  
Common Functions :  
* `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, `SUM() OVER()`, `AVG() OVER()`

```sql
SELECT Name, RANK() OVER(PARTITION BY City ORDER BY Age DESC) AS RankInCity
FROM Lovers;
```

## 6.7 💎 Triggers and Stored Procedures, *Rituals and Sparks*  
**Triggers** : Automated actions fired **before or after events** (INSERT, UPDATE, DELETE).  
**Stored Procedures** : Predefined SQL scripts for **repeated actions**.  

```sql
CREATE TRIGGER AfterNewLover
AFTER INSERT ON Lovers
FOR EACH ROW
BEGIN
    INSERT INTO Notifications(Message) VALUES ('A new admirer has arrived!');
END;
```
