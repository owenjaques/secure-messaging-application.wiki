# Messaging
After users have signed up they can start messaging one another. A high level view is shown below:  

![360diagrams-Initial_Message.drawio.svg](uploads/573a05d7897205a5a9ce80b683128f80/360diagrams-Initial_Message.drawio.svg)  
  
## From the server's view
The server doesn't (and shouldn't) care about a lot of this process. The server's flow looks like the following:

![360diagrams-Messaging_-_Server_View.drawio.svg](uploads/257f0693f5866da19f6e791363affefb/360diagrams-Messaging_-_Server_View.drawio.svg)

## From the client's view
Messaging for the client can be broken down into sending, which encrypts the message, and receiving, which decrypts the message. A simple message from Alice to Bob is displayed below. Both of these processes closely follow the X3DF specifications [1].

### Sending and encrypting messages (Alice)
Sending and encrypting messages from the client follows the flow below. 

![360diagrams-Sending_-_Client.drawio.svg](uploads/6fe470f3b47643bafd58cdd8dafbbf69/360diagrams-Sending_-_Client.drawio.svg)

### Receiving and decrypting messages (Bob)
Receiving and decrypting messages follows a flow very similar to the complete reverse of the previous section. A flow diagram is found below. 

![360diagrams-Receiving_-_Client.drawio_1_.svg](uploads/f90b5f34c4612b17a2939a858643eb21/360diagrams-Receiving_-_Client.drawio_1_.svg)

[1] Retrieved from: https://signal.org/docs/specifications/x3dh/