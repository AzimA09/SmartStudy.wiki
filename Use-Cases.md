# Use Cases

## Overview
This page presents the **Profile/Login** feature’s use case, demonstrating how students interact with the app to access personalized schedules, reminders, and study plans.

---

## Main Actor
**User** - the person logging into SmartStudy to manage academic and personal schedules.

---

## Preconditions
- SmartStudy is installed and running.
- The user has (or will create) an account.

---

## Postconditions
- The user’s identity is authenticated.
- The user’s profile and data are loaded from the database.

---

## Basic Flow
1. User opens the app.  
2. App displays **Login/Sign Up** screen.  
3. User enters credentials.  
4. System verifies credentials with stored data.  
5. User is redirected to the **Dashboard** showing their personalized content.  
6. User can open the **Profile** page to update info or sign out securely.

---

## Alternate Flow
- **Invalid Credentials:** System shows an error and requests retry.  
- **Forgot Password:** User requests reset via email.

---

## Use Case Diagram
*[Placeholder for diagram(?)]*

---

## Related Feature
[Feature 2 – Profile/Login](https://github.com/Azim09/StudySmart/issues/5)

---

[← Back to System Overview](System-Overview)  
[Next → Class Diagrams](Class-Diagrams)
