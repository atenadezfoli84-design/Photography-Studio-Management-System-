# Task Manager - Storage Architecture

## 1. Task Manager

The Task Manager stores and manages user tasks.

Each task contains:

- Task ID
- User ID
- Task title
- Description
- Status
- Priority
- Created date
- Due date

## 2. Main Database

The main database stores permanent application data.

### MySQL

The following data is stored in MySQL:

- Users
- Tasks
- Task status
- Task priority
- Task dates

MySQL is selected because the relationship between users and tasks is structured and clearly defined.

## 3. Cache

Redis is used as the cache layer.

Frequently accessed data such as recently viewed tasks can be stored in Redis to improve performance.

Cache is only used to increase speed and does not replace the main database.

## 4. Storage Architecture

```text
                 Task Manager
                      |
             -------------------
             |                 |
        Main Database        Cache
             |                 |
           MySQL             Redis
             |
       ----------------
       |              |
     Users           Tasks
