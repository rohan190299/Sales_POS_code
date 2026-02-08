📌 Project Overview
Developed as part of the Business Applications Programming (BAP) module, this bespoke Electronic Point of Sale (EPOS) system is designed for a seasonal pop-up business. The application manages real-time inventory, processes multi-item sales transactions, and generates comprehensive business reports—all while operating under strict architectural constraints.

🛠 Technical Constraints & Logic
This project was built to demonstrate a deep understanding of core programming constructs. As per the project brief, the system adheres to the following:

Data Structures: Exclusively utilizes 1D/2D Arrays and Lists for data management. No external databases were permitted.

File I/O: Implements persistent data storage by loading/saving stock levels via .txt files in the local directory.

UI/UX: A Windows Forms application designed for cashier efficiency and real-time feedback.

✨ Key Features
📦 Inventory Management
Dynamic Loading: On startup, the system parses stock data from a text file into a 2D array.

Real-time Tracking: Stock levels update instantly across the UI as transactions occur.

Low-Stock Alerts: Automated visual triggers appear when any item drops below a threshold (5 units).

🛒 Sales & Transactions
Multi-Line Orders: Supports multiple items of varying sizes/weights within a single transaction.

Validation: Built-in logic prevents the sale of out-of-stock items to ensure data integrity.

Search Functionality: High-speed retrieval of historical sales records via Transaction ID or Date.

📊 Comprehensive Reporting
Daily Sales Report: Generates a formatted summary of total units sold and revenue generated.

Persistent Stock Report: Exports current inventory levels to a text file for end-of-day auditing.
