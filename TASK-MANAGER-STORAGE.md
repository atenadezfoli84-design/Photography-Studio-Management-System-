
# Task Manager - Storage Architecture

## 1. Task Manager

Task Manager is an application for creating and managing user tasks.

Each task contains:

- Task ID
- User ID
- Task Title
- Description
- Status
- Priority
- Created Date
- Due Date

---

## 2. Data Model and Relationship

The Task Manager has two main entities:

### Users

- User ID
- Name
- Email

### Tasks

- Task ID
- User ID
- Title
- Description
- Status
- Priority
- Created Date
- Due Date

Each user can have multiple tasks.

```text
User
  |
  | 1
  |
  | *
  v
Task
