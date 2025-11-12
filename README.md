# Redis Data Structures Practice – Task Management System

## Student: Kalvian
### Date: November 2025

---

### 📘 Overview
This project demonstrates the use of four main Redis data structures — Strings, Lists, Sets, and Hashes — to manage user sessions, activities, task tags, and task details in a real-time task management system.

---

### 🔹 Commands Summary

#### Strings (User Sessions)
```bash
SET session:u101 token_12345
GET session:u101
DEL session:u101
Lists (Activity Logs)
bash
Copy code
LPUSH activity:u101 "logged in"
LPUSH activity:u101 "created task T1"
LPUSH activity:u101 "commented on T1"
Sets (Task Tags)
bash
Copy code
SADD tags:T1 urgent frontend bug
SREM tags:T1 frontend
Hashes (Task Details)
bash
Copy code
HSET task:T1 title "Fix login issue" description "Users unable to log in from mobile" assignedTo u101 deadline "2025-09-01"
HMGET task:T1 title assignedTo