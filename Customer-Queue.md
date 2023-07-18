**SCII/02594/2020**

**Philemon Muraya**

**Customer Queue**

**email:murayaphilemon@gmail.com**

Here's a simple sequence diagram for the customer queue module


             +-----------------+             +----------------+
             |    Customer     |             |   Web-Admin    |
             +-----------------+             +----------------+
                     |                              |
                     |                              |
                     |                              |
                     |       Request Queue           |
                     |----------------------------->|
                     |                              |
                     |                              |
                     |                              |
                     |        Queue Number           |
                     |<-----------------------------|
                     |                              |
                     |                              |
                     |                              |
                     |       Next Customer           |
                     |----------------------------->|
                     |                              |
                     |                              |
                     |                              |
                     |       Customer Details        |
                     |<-----------------------------|
                     |                              |
                     |                              |


Below is a simple explanation of how the customer queue sequence diagram above is implemented:

1.The customer accesses the front web-admin page and initiates a request to join the customer queue.

2.The customer's request is sent to the web-admin's server, specifically the Request Queue component.

3.The Request Queue component receives the customer's request and adds it to the queue.

4.The web-admin periodically checks the queue and retrieves the next customer in line.

5.The web-admin sends the queue number to the customer, indicating their position in the queue.

6.The customer receives the queue number and waits for their turn.

7.When it's the customer's turn, the web-admin retrieves the customer's details.

8.The web-admin sends the customer's details back to the customer.

9.The customer receives their details and proceeds with their interaction or transaction with the web-admin.
