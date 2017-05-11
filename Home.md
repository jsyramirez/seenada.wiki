# Welcome to the seenada wiki!

## Seenada Design
### Asset: 
We shall work to protect the messages of our users.
### Stakeholders: 
We shall work to protect the users of our application.
### Adversary Model:
We shall work to stop outside adversary's from intercepting and decrypting messages.
We acknowledge that the Client communication with the server and the Database are the attack surfaces for our adversaries. 
We shall also work to ensure that inside adversaries will not be able to read the messages and passwords of our users.

### Design:
In  order to achieve end to end security we will utilize Pretty Good Privacy with AES in CBC mode, RSA with OAEP, and SHA-512. Messages will be encrypted, messages will be hashed to get a tag, and the keys used to do the two prior steps will be encrypted. Passwords will be hashed with salt prior to being sent to the server. Decryption can only occur when the recipient has the correct public key from the sender and if the tag generated matches the tag the user sent. New public/private keys will be generated every session, ensuring forward security. 


 

