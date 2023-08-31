SHADRACH AMADI

SCII/00642/2020

amadishadrach53@gmail.com

**Admin Transaction Page Documentation**

**Introduction**

The Admin transaction page allows administrators to view and manage transactions made within the system. It provides a comprehensive overview of transaction details such as the time and date, transaction number, and relevant information. Here's an outline of the program flow on the admin transaction page:

**FEATURES**

1.Transaction List: Display a list of transactions with basic information like transaction date, transaction number, and transaction type.

2.Transaction Details: Provide a way to view detailed information about a selected transaction, including name of the customer, transaction date, transaction number, transaction type, amount, sender/receiver details, and any associated notes.

3.Transaction Summary: Display a summary of key transaction statistics

4.Pagination: If there's a large number of transactions, implement infinite scrolling to manage the display of transactions.

5.Transaction History: Offer a way for users to view the transaction history of a specific account or user over time.

6.Account Balances: Display the account balance associated with each transaction for better context.

7.User Profiles: If applicable, link transactions to user profiles or accounts, allowing administrators to access user-specific transaction history.



**PROGRAM FLOW**
1. The admin user accesses the admin transaction page by logging into the application and navigating to the designated URL.
2. The web server receives the request and routes it to the appropriate controller responsible for handling admin-related actions.
3. The controller processes the request and retrieves the transaction data from the database or relevant services.
4. The retrieved transaction data is passed to the view, which generates on the admin transaction page.
5. The transaction details, is sent back to the admin user's web browser as a response on the screen.
7. The admin user can now view and manage transactions made within the system.
8. The admin user may filter or sort the transaction list based on specific criteria, such as date range or transaction type.
9. The admin user's actions, such as selecting a transaction or initiating an action on a transaction, are sent as requests to the server.
10. The server routes the requests to the appropriate controller, which handles the requested actions.
11. The controller processes the admin user's request, updates the transaction data, performs any necessary validations, and communicates with the database or services.
12. After processing the request, the controller sends a response back to the admin user's page.
13. The app receives the response and updates the admin transaction page accordingly, reflecting the changes made to the transaction data.


**SEQUENCE DIAGRAM**










![TRANSACTION](https://github.com/tuk-seed/seed-fe-admin-web/assets/104515356/3f53a85e-f4f1-444e-b8ab-bfadb079bfdb)

