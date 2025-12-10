# 🛠 Installation Guide

This project consists of:
- Backend → Django + PostgreSQL
- Frontend → React + TypeScript

---

## 🗃️ PostgreSQL Setup

```sql
CREATE DATABASE timetable_db;
CREATE USER timetable_user WITH PASSWORD 'timetable_pass';
GRANT ALL PRIVILEGES ON DATABASE timetable_db TO timetable_user;
