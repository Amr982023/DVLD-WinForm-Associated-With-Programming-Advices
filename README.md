🚗 DVLD Management System
📌 Overview

A complete Driver & Vehicle Licensing Department (DVLD) Management System built as a Desktop Application using 3-Tier Architecture (Presentation, Business, Data Access Layers).
The system automates the core DVLD workflows including driver management, license issuance, tests, and records, while ensuring data integrity, security, and scalability.

✨ Features

👤 Person & Driver Management (create, update, search)

🪪 License Management (issue, renew, replace, suspend licenses)

📝 Test Management (theory, practical, vision tests)

🚦 Driving License Applications workflow

📂 License Classes & Fees management

🔐 Authentication & role-based authorization

🗂️ Full history tracking for drivers and licenses

📊 Detailed reports for drivers, licenses, and tests

🧾 Validation rules and business logic enforcement

🕒 Extensive use of SQL Server Stored Procedures

🛠️ Tech Stack

Language: C#

UI: WinForms

Architecture: 3-Tier Architecture

Database: SQL Server

Data Access: ADO.NET

Queries: T-SQL (Stored Procedures, Transactions)

📂 Project Structure

/DVLD → Windows Forms UI (Presentation Layer)

/DVLD.BusinessLayer → Business Logic & Validation

/DVLD.DataAccessLayer → Data Access Layer (ADO.NET, SQL)

/Database → Database scripts

🚀 How to Run

Clone the repository:

git clone https://github.com/YourUsername/DVLD-Management-System.git


Open the solution in Visual Studio.

Restore NuGet packages.

Update the SQL Server connection string in the configuration file.

Execute the SQL scripts in /Database to create the database and stored procedures.

Build and run the application.

Login using the default credentials (if provided in the documentation).

📌 Future Enhancements

🌐 Web-based DVLD system

📱 Mobile-friendly services

🧠 Advanced reporting & analytics

🔗 Integration with external government systems
