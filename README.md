# 🛡️ SQL Database Investigation with MariaDB | Google Cybersecurity Professional Certificate

> **Project Type:** SQL Database Investigation  
> **Platform:** MariaDB Command Line Interface (CLI)  
> **Program:** Google Cybersecurity Professional Certificate (Coursera)  
> **Focus Areas:** SQL Queries • Database Investigation • Asset Management • Endpoint Inventory • Employee Device Investigation • Cybersecurity Operations

---

# 📖 Project Overview

In this hands-on cybersecurity lab, I used the **MariaDB Command Line Interface (CLI)** to investigate an organization's database by writing SQL queries to retrieve, filter, and analyze organizational asset information.

The objective of this exercise was to simulate how cybersecurity analysts interact with enterprise databases to locate endpoints, investigate employee assets, identify vulnerable machines, and retrieve information required for security audits and incident response.

This project demonstrates practical experience using SQL to perform real-world cybersecurity database investigations.

---

# 🎯 Skills Demonstrated

- SQL Query Writing
- MariaDB CLI
- Database Investigation
- Database Schema Analysis
- Information Retrieval
- Data Filtering
- WHERE Clause
- LIKE Operator
- Employee Asset Investigation
- Endpoint Inventory Management
- Security Operations
- Cybersecurity Documentation

---

# 🛠️ Technologies Used

- MariaDB
- SQL
- Linux Terminal
- Google Cloud Skills Boost (Qwiklabs)
- GitHub

---

# 📂 Database Tables Investigated

## machines

Contains information about organization devices.

| Column | Description |
|---------|-------------|
| device_id | Unique device identifier |
| operating_system | Installed operating system |
| email_client | Installed email application |
| OS_patch_date | Last operating system update |
| employee_id | Assigned employee |

---

## employees

Contains employee information.

| Column | Description |
|---------|-------------|
| employee_id | Employee ID |
| device_id | Assigned device |
| username | Employee username |
| department | Employee department |
| office | Employee office location |

---

# 🧪 Task 1-List All Organization Machines

## Objective

Retrieve every machine in the organization together with its operating system.

## SQL Query

```sql
SELECT device_id, operating_system
FROM machines;
```

### Purpose

This query displays all registered organization devices and their installed operating systems. It is commonly used during endpoint inventory reviews and asset management.

---

# 🧪 Task 2-Examine Database Structure

## Objective

Inspect the database schema before writing additional queries.

## SQL Query

```sql
DESCRIBE machines;
```

```sql
DESCRIBE employees;
```

### Purpose

Using the `DESCRIBE` command helps identify:

- Available columns
- Data types
- Primary keys
- Nullable fields

Understanding the database schema is an essential step before performing investigations.

---

# 🧪 Task 3-Retrieve Machines Running OS 2

## Objective

Locate every organizational machine currently running **OS 2**.

## SQL Query

```sql
SELECT device_id, operating_system
FROM machines
WHERE operating_system = 'OS 2';
```

### Purpose

Filtering operating systems allows analysts to:

- Identify vulnerable systems
- Locate outdated operating systems
- Prepare operating system upgrade plans
- Support patch management initiatives

---

# 🧪 Task 4-List Employees in the Finance Department

## Objective

Retrieve employee records belonging to the Finance department.

## SQL Query

```sql
SELECT *
FROM employees
WHERE department = 'Finance';
```

### Purpose

Department-specific investigations are commonly performed during:

- Security audits
- Insider threat investigations
- Asset ownership verification
- Access reviews

---

# 🧪 Task 5-List Employees in the Sales Department

## Objective

Retrieve employee records belonging to the Sales department.

## SQL Query

```sql
SELECT *
FROM employees
WHERE department = 'Sales';
```

### Purpose

Filtering employee records by department allows analysts to quickly identify users associated with a particular business unit during investigations.

---

# 🧪 Task 6-Identify a Specific Employee Office

## Objective

Locate employees assigned to the **South-109** office.

## SQL Query

```sql
SELECT *
FROM employees
WHERE office = 'South-109';
```

### Purpose

Office-based filtering is useful when investigating:

- Physical security incidents
- Office-specific device inventories
- Regional security events

---

# 🧪 Task 7-Identify Employees Located in South Offices

## Objective

Retrieve employees whose office location begins with **South**.

## SQL Query

```sql
SELECT *
FROM employees
WHERE office LIKE 'South%';
```

### Purpose

The `LIKE` operator performs pattern matching, enabling analysts to search for records sharing common naming conventions.

This technique is frequently used when filtering:

- Office locations
- Email addresses
- Hostnames
- Usernames
- IP ranges
- Device naming standards

---

# 🔍 SQL Concepts Practiced

- SELECT
- FROM
- WHERE
- LIKE
- DESCRIBE
- Filtering Records
- Pattern Matching
- Database Schema Exploration
- Database Investigation

---

# 🛡️ Cybersecurity Relevance

SQL is an essential skill for cybersecurity professionals because security analysts frequently investigate enterprise databases to:

- Locate vulnerable endpoints
- Track employee assets
- Support incident response investigations
- Verify device ownership
- Review operating system deployment
- Assist vulnerability management
- Generate security reports
- Audit organizational assets

These investigations are commonly performed by:

- SOC Analysts
- Cybersecurity Analysts
- Incident Responders
- Threat Hunters
- Digital Forensics Analysts
- Vulnerability Management Teams
- Security Engineers

---

# 📚 What I Learned

Throughout this lab, I strengthened my ability to:

- Navigate relational databases
- Understand database schemas
- Write SQL queries confidently
- Filter records efficiently
- Perform cybersecurity investigations using SQL
- Retrieve organizational asset information
- Analyze employee and machine relationships
- Apply SQL to real-world cybersecurity scenarios

---

# 🚀 Key Takeaways

This project reinforced that SQL is a fundamental cybersecurity skill. Security professionals rely on SQL daily to investigate incidents, locate compromised systems, analyze organizational assets, and support security operations.

Completing this lab improved my understanding of how database investigations contribute to endpoint security, vulnerability management, and enterprise incident response.

---

# 📸 Screenshots

```markdown
[List Machines](https://imgur.com/NzB22Er)

[Describe Tables](https://imgur.com/JrdKEit)

[OS 2 Machines](https://imgur.com/L8n3eGN)

[Finance Department](https://imgur.com/WuTSVex)

[Sales Department](https://imgur.com/8NKF1Yl)

[South Office Search](https://imgur.com/fmQTF6o)
```

---

# 🎓 Course

**Google Cybersecurity Professional Certificate**

Hands-on SQL database investigation using MariaDB to retrieve, filter, and analyze organizational endpoint and employee information.

---

# 👨‍💻 Author

**Constantine Edie**

Aspiring Cybersecurity Analyst | Google Cybersecurity Professional Certificate Candidate

Currently building a practical cybersecurity portfolio through hands-on labs covering:

- Linux
- SQL
- SIEM
- Network Security
- Incident Response
- Threat Detection
- Python
- Cybersecurity Automation

---

⭐ *If you found this project helpful or interesting, feel free to star the repository and follow my cybersecurity journey as I continue building real-world security projects.*
