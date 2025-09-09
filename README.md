# 📦 SCD2 Warehousing Implementation

This project demonstrates a SQL Server implementation of Slowly Changing Dimension Type 2 (SCD2) for tracking changes in warehouse data.

## 🧠 What is SCD2?

SCD2 is a data warehousing technique used to maintain historical records of dimension changes. It ensures that when a dimension attribute changes, the old record is preserved and a new one is added.

## 📂 Tables

- `warehousing_stg`: Staging table for incoming data.
- `warehousing_dim`: Dimension table storing current and historical records.
- `warehousing_his`: History table archiving inactive records.

## ⚙️ Stored Procedure

The `sp_warehousing` procedure performs the following:
1. Creates necessary tables if they don't exist.
2. Loads initial data into the dimension table.
3. Detects changes in the staging data.
4. Marks old records as inactive and moves them to history.
5. Inserts new records with updated data.

## 🚀 How to Use

1. Insert data into `warehousing_stg`.
2. Run `EXEC sp_warehousing;` to process changes.
3. Query `warehousing_dim` and `warehousing_his` to view current and historical data.
