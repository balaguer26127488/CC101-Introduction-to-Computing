# SORSOGON STATE UNIVERSITY - BULAN CAMPUS
## COLLEGE OF INFORMATION AND COMMUNICATIONS TECHNOLOGY

### ASSIGNMENT: EXPLORING DATABASE PROVIDERS
**Course:** CC 101 Introduction to Computing  
**Name:** Mark Joseph A. Balaguer  
**Program and Section:**  
**Date:** November 27, 2026  

---

### Part A. Choose Five Database Products
The five selected products include three relational databases (**MySQL**, **PostgreSQL**, and **SQLite**) and two NoSQL document databases (**MongoDB** and **Cloud Firestore**).

---

### Part B. Complete the Comparison Table

| No. | Database (Developer) | Type | License | Best For |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **MySQL** (Oracle Corporation) | Relational | Open-source Community Edition (GPL); paid Enterprise Edition | Websites, business systems, and transaction-based applications |
| 2 | **PostgreSQL** (PostgreSQL Global Development Group) | Relational | Open-source (PostgreSQL License) | Systems needing reliable transactions, complex queries, and related data |
| 3 | **SQLite** (SQLite Development Team) | Relational, embedded | Public domain (free to use) | Small offline applications and local databases on one device |
| 4 | **MongoDB** (MongoDB, Inc.) | NoSQL - document | Free under SSPL; commercial licenses available | Applications with flexible or changing data structures and large-scale document data |
| 5 | **Cloud Firestore** (Google Firebase) | NoSQL - document | Free quota with usage-based paid service | Mobile and web apps needing real-time data updates and flexible records |

---

### Part C. Write a Short Profile for Each Database

#### 1. MySQL
* **Name and Developer:** MySQL is a relational database management system developed by Oracle Corporation.
* **Deployment:** It can be installed on a computer or server and can also be used through cloud-hosted services.
* **Real-World User:** Norwegian Cruise Line Holdings uses MySQL Enterprise Edition as a primary database for shipboard operations (MySQL, n.d.-b).
* **One Strength:** It supports transactions, replication, and high-availability features for applications that need dependable data access.
* **One Limitation:** Full server setup and administration may be unnecessary for a very small, single-computer offline program.

#### 2. PostgreSQL
* **Name and Developer:** PostgreSQL is an open-source object-relational database developed by the PostgreSQL Global Development Group.
* **Deployment:** It can be installed on an organization's own server or computer, or used through cloud database services.
* **Real-World User:** Instagram Engineering described using PostgreSQL in Instagram's backend database system (Instagram Engineering, 2011).
* **One Strength:** It supports complex queries, foreign keys, triggers, and transaction integrity, making it useful for connected records.
* **One Limitation:** It generally needs a separate database server and more administration than a lightweight embedded database such as SQLite.

#### 3. SQLite
* **Name and Developer:** SQLite is an embedded relational database engine maintained by the SQLite Development Team.
* **Deployment:** It is embedded directly inside an application and stores its database in a local file; it does not need a separate server.
* **Real-World User:** The SQLite project lists Firefox among the applications that use SQLite (SQLite, n.d.-b).
* **One Strength:** It is compact, serverless, requires almost no setup, and keeps the database in a single file.
* **One Limitation:** It is not the best choice for a system with many users making simultaneous writes across several computers.

#### 4. MongoDB
* **Name and Developer:** MongoDB is a NoSQL document database developed by MongoDB, Inc.
* **Deployment:** It can run on a self-managed server or be used as a managed cloud service through MongoDB Atlas.
* **Real-World User:** Occidental Petroleum (Oxy) uses MongoDB Atlas for a document-management and modernization solution (MongoDB, n.d.-b).
* **One Strength:** Its flexible BSON document structure can store records with different fields, which is useful when application data changes.
* **One Limitation:** It may be less convenient than a relational database when an application depends heavily on many linked tables and complex joins.

#### 5. Cloud Firestore
* **Name and Developer:** Cloud Firestore is a NoSQL document database provided by Google as part of Firebase.
* **Deployment:** It is a fully managed cloud service accessed by mobile, web, and server applications.
* **Real-World User:** Hawkin Dynamics migrated from Firebase Realtime Database to Cloud Firestore for its applications (Firebase, n.d.-b).
* **One Strength:** It supports real-time listeners and offline support, allowing connected apps to receive updates when stored data changes.
* **One Limitation:** Usage-based charges can grow as document reads, writes, deletes, storage, and network use increase.

---

### Part D. Recommend a Database

1. **Campus library system:**  
   I recommend **PostgreSQL**. It is a relational database, so books, borrowers, and loans can be stored in separate tables and connected using keys. It supports transactions and data integrity, which help prevent inaccurate loan records. Multiple staff members can work with the same server database from different computers.
2. **Mobile chat application:**  
   I recommend **Cloud Firestore**. It is a NoSQL document database that can store message records with flexible fields, such as text and other message details. Its real-time listeners allow connected phones to receive updates when messages change. Its managed cloud service also avoids the need for the startup to maintain its own database server.
3. **Sari-sari store inventory on one laptop:**  
   I recommend **SQLite**. It is a relational database that is embedded in the inventory program and stores information in a local file. It does not require an internet connection or a separate database server. This makes it suitable for a simple inventory system used on one laptop.

---

### Part E. List Your References

The following official documentation and product case studies were used for the comparison and profiles:

* Firebase. (n.d.-a). *Cloud Firestore data model*. Firebase Documentation. https://firebase.google.com/docs/firestore/data-model
* Firebase. (n.d.-b). *Cloud Firestore*. Firebase. https://firebase.google.com/products/firestore
* Firebase. (n.d.-c). *Understand Cloud Firestore billing*. Firebase Documentation. https://firebase.google.com/docs/firestore/pricing
* Instagram Engineering. (2011, December 1). *What powers Instagram: Hundreds of instances, dozens of technologies*. Medium. https://medium.com/instagram-engineering/what-powers-instagram-hundreds-of-instances-dozens-of-technologies-adf2e22da2ad
* MongoDB. (n.d.-a). *MongoDB licensing*. https://www.mongodb.com/legal/licensing/community-edition
* MongoDB. (n.d.-b). *Oxy saves $4 million with native MongoDB solution that extracts 1.5 million documents*. https://www.mongodb.com/solutions/customer-case-studies/occidental-petroleum
* MySQL. (n.d.-a). *MySQL Community Edition*. Oracle. https://www.mysql.com/products/community/index.html
* MySQL. (n.d.-b). *MySQL Enterprise Edition: Customer successes*. Oracle. https://www.mysql.com/products/enterprise/testimonials/
* PostgreSQL Global Development Group. (n.d.). *What is PostgreSQL?* PostgreSQL Documentation. https://www.postgresql.org/docs/current/intro-whatis.html
* SQLite. (n.d.-a). *About SQLite*. https://www.sqlite.org/about.html
* SQLite. (n.d.-b). *Most widely deployed and used database engine*. https://www.sqlite.org/mostdeployed.html