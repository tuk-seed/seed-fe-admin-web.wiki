TITLE: Inbox  AUTHOR: Mansour Salim-SCII/00623/2020  EMAIL: mansur.s.daya@gmail.com 
# INTRODUCTION
This module enables the user to deliver personalized messages in real time based on the actions they perform on the website .These messages are stacked under the web inbox window, and user can access them later.

# PROGRAM FLOW

1. ## User Login
 User logs in to the app using their credentials. If they are valid user gains access to their account and the inbox feature.

2. ## Retrieving Inbox Data
Once logged in the application fetches the user's inbox data from the server.

3. ## Displaying Inbox Messages
Shows messages summaries including sender, subject, timestamps and a snippet of the massage content.

4. ## Reading Messages
When user clicks on a message the full message content is retrieved from the server.

5. ##  Composing and Sending Messages
User may have the option to compose new messages by clicking the compose button. The application opens a message composing window allowing the user to write the message.

# FEATURES

1. ## Message Listing: 
      displays a list of messages, showing essential details like sender, subject etc.
2. ## Message viewing: 
      User can click the message to view its full content.
3. ## Compose and send: 
      User can compose new messages, specify recipients and a subject and write the message body.

# SEQUENCE DIAGRAM




User            Admin           Messaging System
 |                |                     |
 |                |                     |
 |                |                     |
 |                |                     |
 |                |                     |
 |                |      Select User    |
 |                |------------------->|
 |                |                     |
 |                |    Display Users    |
 |                |<--------------------|
 |                |                     |
 |  Select User   |                     |
 |--------------->|                     |
 |                |                     |
 |  Compose Msg   |                     |
 |--------------->|                     |
 |                |   Compose Message   |
 |                |-------------------->|
 |                |                     |
 |                |   Message Created   |
 |                |<--------------------|
 |                |                     |
 |  Send Message  |                     |
 |--------------->|                     |
 |                |   Message Sent      |
 |                |-------------------->|
 |                |                     |
 |                |                     |













