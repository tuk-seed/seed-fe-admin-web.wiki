Levy Ongulo
levyfrank71@gmail.com
SCII/00645/2020

Introduction:
The current load area feature grants administrators real-time visibility into the devices connected to the system. It offers essential information including:

- Device name
- Device owner
- Current charge percentage
- Estimated time remaining until full charge

Program Flow:
When the administrator accesses the admin page home screen, they can interact with the preview of the current load area. By clicking on it, a comprehensive list of connected devices is presented, showcasing the previously mentioned attributes (device name, owner, charge percentage, and remaining charge time).

Sequence Diagram:

Process description;
Participant Admin
Participant System

Admin->System: Access admin page home screen
System->Admin: Display home screen

Admin->System: Click on current load area preview
System->System: Retrieve real-time device data
System->Admin: Display list of connected devices

         +-----------------+             +----------------+
         |     ADMIN       |             |     SYSTEM     |
         +-----------------+             +----------------+
                 |                              |
                 |                              |
                 |                              |
                 |      access admin page       |
                 |         home screen          |
                 |----------------------------->|
                 |                              |
                 |                              |
                 |                              |
                 |    display home screen       |
                 |<-----------------------------|
                 |                              |
                 |                              |
                 |                              |
                 |  Click on current load area  |
                 |             preview          |
                 |----------------------------->|
                 |                              |
                 |                              |
                 |                              |
                 |       Display list of        |
                 |       connected devices      |
                 |<-----------------------------|
                 |                              |
                 |                              |
