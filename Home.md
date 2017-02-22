# Welcome to the seenada wiki!

## Seenada Design
###Asset: 
We shall work to protect the messages of our users.
###Stakeholders: 
We shall work to protect the users of our application.
###Adversary Model:
We shall work to stop outside adversary's from intercepting and decoding messages, as the Client and Database are the attack surfaces for our adversaries. We shall also work to ensure that inside adversaries will not be able to read the messages of users, by not allowing them to pull the keys of our users to decode messages.

###Design:
In order to achieve end to end security, user account information and messages will be encrypted prior to being sent and stored. Using RSA, we will ensure that only those possessing the correct public and private keys will be able to decrypt messages. We will ensure that users are authenticated and do actions that they have been given permission to perform. We will ensure that our database is free from code injection by adversarial users. If any unusual actions are being performed by our users, it will be logged and they will be shut out of the system.


 

