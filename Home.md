SHADRACH AMADI

SCII/00642/2020

amadishadrach53@gmail.com

**Admin Transaction Page Documentation**
The admin transaction page
allows administrators to view and manage transactions made within the system. It provides a comprehensive overview of transaction details such as the time and date, transaction number, and relevant information. Here's an outline of the program flow on the admin transaction page:

**PROGRAM FLOW**
1. The user logs in to the admin dashboard.
2. The user clicks on the "Transactions" icon.
3. The transaction page is displayed, showing all of the transactions that have been made.
4. The user can filter the transactions by date, time, or transaction number.
5. The user can view the details of a specific transaction by clicking on it.
6. The user can export the transaction data to a CSV file.

**SEQUENCE DIAGRAM**

User Browser       Web Server
      |                   |
      |   Request:        |
      |   Login           |
      |------------------>|
      |                   |
      |   Response:       |
      |   Logged in       |
      |<------------------|
      |                   |
      |   Request:        |
      |   Click "Transactions"|
      |------------------>|
      |                   |
      |   Response:       |
      |   Transactions page displayed|
      |<------------------|
      |                   |
      |   Request:        |
      |   Filter transactions|
      |------------------>|
      |                   |
      |   Response:       |
      |   Transactions filtered|
      |<------------------|
      |                   |
      |   Request:        |
      |   View transaction details|
      |------------------>|
      |                   |
      |   Response:       |
      |   Transaction details displayed|
      |<------------------|
      |                   |
      |   Request:        |
      |   Export transaction data|
      |------------------>|
      |                   |
      |   Response:       |
      |   Transaction data exported|
      |<------------------|
      |                   |



