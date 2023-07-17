SHADRACH AMADI

SCII/00642/2020

amadishadrach53@gmail.com

**Admin Transaction Page Documentation**
The admin transaction page
allows administrators to view and manage transactions made within the system. It provides a comprehensive overview of transaction details such as the time and date, transaction number, and relevant information. Here's an outline of the program flow on the admin transaction page:

**PROGRAM FLOW**
1. The admin user accesses the admin transaction page by logging into the application and navigating to the designated URL.
2. The web server receives the request and routes it to the appropriate controller responsible for handling admin-related actions.
3. The controller processes the request and retrieves the transaction data from the database or relevant services.
4. The retrieved transaction data is passed to the view, which generates the HTML markup for the admin transaction page.
5. The generated HTML, including the transaction details, is sent back to the admin user's web browser as a response.
6. The admin user's browser renders the received HTML, displaying the admin transaction page on the screen.
7. The admin user can now view transactions made within the system.
8. The admin user may filter or sort the transaction list based on specific criteria, such as date range or transaction type.
9. The admin user's actions, such as selecting a transaction or initiating an action on a transaction, are sent as requests to the server.
10. The server routes the requests to the appropriate controller, which handles the requested actions.
11. The controller processes the admin user's request, updates the transaction data, performs any necessary validations, and communicates with the database or services.


**SEQUENCE DIAGRAM**

Admin Browser        Web Server           Database/Services
      |                   |                       |
      |  Request:         |                       |
      |  GET /admin/      |                       |
      |  transactions    |                       |
      |------------------>|                       |
      |                   |                       |
      |                   |   Retrieve data       |
      |                   |<----------------------|
      |                   |                       |
      |                   |   Generate HTML       |
      |                   |---------------------->|
      |                   |                       |
      |     HTML Markup   |                       |
      |<------------------|                       |
      |                   |                       |
      |    Render HTML    |                       |
      |------------------>|                       |
      |                   |                       |
      |   User Interaction|                       |
      |                   |                       |
      |    Filter/Sort    |                       |
      |     Transactions  |                       |
      |------------------>|                       |
      |                   |                       |
      |   Transaction     |                       |
      |      Actions:     |                       |
      |   Select/Delete/  |                       |
      |   Update          |                       |
      |------------------>|                       |
      |                   |                       |
      |                   |   Process Actions     |
      |                   |---------------------->|
      |                   |                       |
      |                   |   Update Database     |
      |                   |---------------------->|
      |                   |                       |
      |                   |   Validate Actions    |
      |                   |---------------------->|
      |                   |                       |
      |                   |       Update          |
      |                   |       HTML            |
      |                   |<----------------------|
      |                   |                       |
      |    Response:      |                       |
      |   Transaction     |                       |
      |      Result       |                       |
      |<------------------|                       |
      |                   |                       |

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

