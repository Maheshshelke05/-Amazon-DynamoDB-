<!-- 🌩️ AWS DynamoDB | NoSQL Automation Project -->

<h1 align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/f/fd/DynamoDB.png" width="80px" />
  <br>
  ⚡ Amazon DynamoDB Automation Project
</h1>

<h3 align="center">
🚀 Fully Managed, Serverless NoSQL Database | AWS Hands-On Project
</h3>

---

<p align="center">
  <img src="https://i.gifer.com/7VE.gif" width="120px" />  
  <br>
  <b>Automate Table Creation • Insert & Query Data • Master AWS DynamoDB</b>
</p>

---

## 🧠 Overview

**Amazon DynamoDB** is a **fully managed NoSQL database** service from AWS.  
It’s designed for **fast performance**, **auto-scaling**, and **multi-AZ reliability**.  
Ideal for apps that require massive read/write throughput and low-latency performance.

In this project, you’ll learn to:
- ✅ Create and configure DynamoDB tables  
- ✅ Add and edit data using the AWS Console  
- ✅ Query information using **PartiQL (SQL for DynamoDB)**  
- ✅ Understand **Local & Global Secondary Indexes**

---

## 🧰 Service Used
- **AWS DynamoDB**

---

## 🎯 Project Objectives
- 🏗️ Create DynamoDB tables  
- ✍️ Add and edit table rows  
- 🔍 Query information using PartiQL  
- 🧩 Configure Local & Global Indexes  

---

## 🚀 Step-by-Step Implementation

### 🪣 Step 1: Log in to AWS Console
1. Go to [AWS Management Console](https://aws.amazon.com/console/).  
2. Sign in with your AWS credentials.  
3. In the search bar, type **DynamoDB** → Select it.

---

### 🧱 Step 2: Create a Basic Table

| Field | Value |
|-------|--------|
| **Table Name** | Forum |
| **Partition Key** | Name *(String)* |

**Provisioned Capacity:**
- Read: 10  
- Write: 2  

✅ Go to **Create Table** → Enter details → Choose **Customize settings** → Click **Create Table**

> 🎉 You’ve successfully created your first DynamoDB table!

---

### 🗂️ Step 3: Create Tables with Indexes

#### 🧩 Table 1 — `Thread`
```text
Table name: Thread
Partition key: ForumName (String)
Sort key: Subject (String)
```

**Local Secondary Index (LSI):**
```
Sort Key: CreationDate (String)
Projection: All
```

**Provisioned Capacity:**
- Read: 10  
- Write: 2  

✅ Click **Create Table**

---

#### 🌍 Table 2 — `Reply`
```text
Table name: Reply
Partition key: ID (String)
Sort key: CreationDate (String)
```

**Global Secondary Indexes (GSI):**

1️⃣ GSI #1  
```
Partition key: ID (String)
Sort key: Sticky (String)
Projection: All
```

2️⃣ GSI #2  
```
Partition key: AuthorId (String)
Sort key: CreationDate (String)
Projection: All
```

**Provisioned Capacity:**
- Read: 10  
- Write: 5  

✅ Click **Create Table**

> ⚙️ Now you have DynamoDB tables with LSI and GSI for optimized performance.

---

### 🧩 Step 4: Insert Data into DynamoDB Tables

1. Go to **Explore items** → Select **Forum**.  
2. Click **Create item**.  
3. Enter attributes:
   - `Name` (Partition Key)
   - `Description` (String)
4. Click **Create item** and repeat 3–4 times.  

Now repeat for **Thread Table**:
- Required attributes:
  - `ForumName` (Partition Key)
  - `Subject` (Sort Key)
  - `CreationDate` (String)

✅ Add at least 4 entries.

---

### ✏️ Step 5: Edit Items

1. Go to **Explore items** → Select **Forum**.  
2. Click on any item → Update value → Save & Close.

⚠️ *Changing partition key recreates the item.*

---

### 🔍 Step 6: Query Using PartiQL

**PartiQL** = SQL-compatible language for DynamoDB.

1. Go to **PartiQL Editor** → Select **Thread**.  
2. Click **Scan Table** → Editor auto-generates:
   ```sql
   SELECT * FROM "Thread"
   ```
3. Click **Run** to execute.  

To query specific data:
```sql
SELECT * FROM "Thread" WHERE "Subject" = 'Intro to cool stuff'
```

✅ You’ll see only matching records.

---

### ❌ Step 7: Delete a DynamoDB Table

1. Go to **Tables** → Select `Thread`.  
2. Click **Delete** → Type `confirm` → Delete.  
3. Refresh the list.

✅ Table deleted successfully.

---

## 🧾 Key Concepts Recap

| Concept | Description |
|----------|--------------|
| **Partition Key** | Unique identifier for each item |
| **Sort Key** | Enables sorting & range queries |
| **Local Secondary Index (LSI)** | Same partition key, new sort key |
| **Global Secondary Index (GSI)** | Different partition/sort key combo |
| **Provisioned Capacity** | Defines read/write throughput |

---

## ⚙️ DynamoDB Architecture Overview

![Project Overview](./img/mahi.png)

---

## 🧭 What You Learned

- ✅ Creating and configuring DynamoDB tables  
- ✅ Managing Local & Global Indexes  
- ✅ Inserting and editing data  
- ✅ Querying data with PartiQL  
- ✅ Deleting tables safely  

---

## 👨‍💻 Author

**🧑‍💻 Mahesh Shelke**  
🚀 *DevOps & Cloud Practitioner | AWS | CI/CD | Serverless | Python Developer*  

📫 **Connect With Me:**  
- 🌐 [GitHub](https://github.com/Maheshshelke05)  
- 💼 [LinkedIn](https://linkedin.com/in/maheshshelke05)

---

<p align="center">
  <img src="https://github.com/abhisheknaiidu/abhisheknaiidu/blob/master/code.gif?raw=true" width="400px"/>
  <br>
  <b>“Build • Automate • Scale — with AWS DynamoDB”</b>
</p>

---

### 🌟 Project Status: ✅ Completed

<h4 align="center">
  <img src="https://github.com/kroim/profile/blob/main/animation_500_kxa883sd.gif" width="200px"/>
  <br>
  Thanks for Visiting 💙
</h4>
