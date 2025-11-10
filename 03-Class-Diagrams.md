# Class Diagrams

## Overview
This section shows the conceptual and detailed class diagrams for SmartStudy’s **Profile/Login** system.  
These diagrams illustrate how the app’s objects (User, AuthManager, DatabaseManager, etc.) interact to provide a secure and personalized experience.

---

## Conceptual Diagram
*[Placeholder for diagram(?)]*

---

## Conceptual Design
**Key Classes:**
- `User` — represents the student using the system (name, email, password hash, preferences).  
- `AuthManager` — handles authentication, login, logout, and password hashing.  
- `DatabaseManager` — manages saving and retrieving user data.  
- `ProfilePage` — displays user data and allows edits.  
- `Dashboard` — integrates user info with schedule, reminders, and tasks.

---

## Detailed Design
```text
+-------------------+
|      User         |
+-------------------+
| - name: String    |
| - email: String   |
| - passwordHash: String |
| - preferences: Map |
+-------------------+
| +getEmail()       |
| +setEmail()       |
| +verifyPassword() |
+-------------------+

            1
            |
            | uses
            |
+-------------------+
|   AuthManager     |
+-------------------+
| +signUp(User)     |
| +logIn(email,pw)  |
| +logOut()         |
| +hashPassword()   |
+-------------------+

            |
            | accesses
            v
+-------------------+
| DatabaseManager   |
+-------------------+
| +saveUser(User)   |
| +loadUser(email)  |
| +updateUser(User) |
| +deleteUser(email)|
+-------------------+

          |
          | updates
          v
+-------------------+
|  ProfilePage      |
+-------------------+
| +displayProfile() |
| +editProfile()    |
+-------------------+

          |
          | displays data to
          v
+-------------------+
|  Dashboard        |
+-------------------+
| +loadTasks()      |
| +showReminders()  |
| +showSchedule()   |
+-------------------+
```

---

## Notes
- `AuthManager` handles sign-in logic and password hashing.  
- `DatabaseManager` connects to the persistence layer.  
- `User` data flows into the `Dashboard` and `ProfilePage`.  
- This structure ensures modularity and secure handling of personal data.

---

[← Back to Use Cases](Use-Cases)
