SHADRACH AMADI

SCII/00642/2020

amadishadrach53@gmail.com

**Admin Transaction Page Documentation**
**Introduction**

The Admin transaction page allows administrators to view and manage transactions made within the system. It provides a comprehensive overview of transaction details such as the time and date, transaction number, and relevant information. Here's an outline of the program flow on the admin transaction page:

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
12. After processing the request, the controller sends a response back to the admin user's pAGE.
13. The app receives the response and updates the admin transaction page accordingly, reflecting the changes made to the transaction data.


**SEQUENCE DIAGRAM**
![TRANSACTION SEQUENCE DIAGRAM](https://github.com/tuk-seed/seed-fe-admin-web/assets/104515356/fd94fcd5-7986-4cab-a793-35b9a938e11b)


