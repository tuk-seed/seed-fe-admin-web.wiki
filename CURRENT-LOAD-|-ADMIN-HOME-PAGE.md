Levy Ongulo
levyfrank71@gmail.com
SCII/00645/2020

INTRODUCTION
The current load area allows the administrator to view the devices that are connected to the system at any given time.
Its other features include:
1. Device name
2. Device owner
3. Charge percentage as of that time
4. Remaining charge time till full

PROGRAM FLOW
On clicking the preview of the current load area in the admin page home screen, the full list of devices with all the earlier stated features is clearly visible to the administrator(that is device name, owner, charge percentage, and remaining charge time)

SEQUENCE DIAGRAM
[ADMIN.docx](https://github.com/tuk-seed/seed-fe-admin-web/files/12074124/ADMIN.docx)

ADMIN                                              CURRENT LOAD COMPONENT
  |-------------------- get dynamic data --------------------|           
  |-------------------return dynamic data--------------------|
