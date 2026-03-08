# 🎓 Viva Questions & Answers

## Splitzy – Group Bill Split Application

---

# 1. What is your project about?

**Answer:**
My project is **Splitzy – Group Bill Split Application**, which is a mobile application developed using **Flutter and Firebase**. The purpose of the application is to help users manage and split shared expenses within a group. Users can create groups, add expenses, split bills equally or unequally, and track balances among members. The system automatically calculates who owes money and who should receive payments.

---

# 2. What problem does your project solve?

**Answer:**
When people travel together or share expenses, it becomes difficult to manually track who paid and how much each person owes. Manual calculations often lead to confusion and errors. Splitzy solves this problem by providing an automated system that records expenses, calculates individual shares, and manages settlements transparently.

---

# 3. Which technologies did you use in your project?

**Answer:**
The technologies used in my project are:

Frontend: Flutter Framework
Programming Language: Dart
Backend Services: Firebase
Database: Cloud Firestore
Authentication: Google Sign-In using Firebase Authentication
Development Tools: Android Studio and Visual Studio Code

---

# 4. Why did you choose Flutter for development?

**Answer:**
Flutter was chosen because it allows **cross-platform development**, meaning a single codebase can run on both Android and iOS devices. It provides fast development, rich UI components, and high performance, making it suitable for mobile applications like Splitzy.

---

# 5. Why did you choose Firebase as the backend?

**Answer:**
Firebase was chosen because it provides a **real-time cloud database, authentication services, and secure data storage**. It also eliminates the need to manage servers manually and supports real-time synchronization across multiple users.

---

# 6. What is Cloud Firestore?

**Answer:**
Cloud Firestore is a **NoSQL cloud database provided by Firebase** that stores data in collections and documents. It allows real-time synchronization of data between users and supports scalable and secure data storage.

---

# 7. What are the main features of your application?

**Answer:**
The main features of Splitzy include:

* Google Sign-In authentication
* Custom avatar creation
* Group creation and joining using unique codes
* Adding group expenses
* Equal and unequal bill splitting
* Automatic balance calculation
* Settlement request system
* CSV export of expense data
* Admin panel monitoring

---

# 8. What is equal split and unequal split?

**Answer:**
Equal split means dividing the expense equally among all selected members. For example, if the total expense is ₹100 and there are 4 members, each person pays ₹25.

Unequal split allows the user to manually specify how much each member should pay. This is useful when expenses are not shared equally.

---

# 9. How does your system calculate balances?

**Answer:**
When an expense is added, the system records the total amount and identifies who paid. Based on the split method, the system calculates each member's share and updates the balances automatically. It shows whether a user **owes money or should receive money**.

---

# 10. What is the purpose of the settlement feature?

**Answer:**
The settlement feature allows users to send payment requests to other members. Once the receiver approves the request, the system updates the balances and marks the settlement as completed.

---

# 11. What is a Data Flow Diagram (DFD)?

**Answer:**
A Data Flow Diagram represents how data moves within a system. It shows how data enters the system, how it is processed, and where it is stored.

---

# 12. What is an ER Diagram?

**Answer:**
An Entity Relationship Diagram represents the structure of the database. It shows entities, their attributes, and relationships between them.

In Splitzy, examples of entities are **User, Group, Expense, Settlement**, etc.

---

# 13. What is UML?

**Answer:**
UML stands for **Unified Modeling Language**. It is used to visually represent system design and workflows. Examples include Use Case Diagrams and Activity Diagrams.

---

# 14. What testing methods did you use?

**Answer:**
The project used several testing methods including:

* Unit Testing
* Integration Testing
* System Testing
* User Acceptance Testing

These tests ensured that all features work correctly and the system is reliable.

---

# 15. What security features are implemented in your project?

**Answer:**
Security features include:

* Google Authentication
* Firebase Security Rules
* Encrypted data transmission
* Role-based access control
* Secure admin login

---

# 16. What are the limitations of your project?

**Answer:**
Some limitations include:

* Requires internet connection
* No direct payment gateway integration
* Limited financial analytics
* No push notification system
* Limited offline functionality

---

# 17. What future improvements can be added?

**Answer:**
Future improvements include:

* Online payment gateway integration
* Push notification system
* Advanced expense analytics
* Offline functionality
* Multi-admin support

---

# 18. What is the role of the admin panel?

**Answer:**
The admin panel allows administrators to monitor users, groups, expenses, and settlements. It helps maintain system security and ensures proper system management.

---

# 19. What is the biggest challenge you faced during development?

**Answer (good viva answer):**
The biggest challenge was managing real-time data synchronization between multiple users using Firebase. Ensuring that expenses and balances update correctly for all group members required careful database structure and testing.

---

# 20. If you had more time, what would you improve in this project?

**Answer:**
If I had more time, I would implement payment gateway integration, push notifications, advanced analytics dashboards, and offline expense recording to make the system more powerful and user-friendly.
