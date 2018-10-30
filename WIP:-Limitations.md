Remember that this is a student research project. This means, we left some things out you would usually implement. Have a look at the Requirements for further information about performance and such. 

In this document, we want to give specific reasons for some of the ideas we left out.

# Security/Privacy

We too think that it's very hard to add security into a product after it's been written. However, this project is not intended for production use as-is and we will not take great care to security.

We do not take care of what information a user's browser will exchange during signalling or during the actual WebRTC session.

# Fault Tolerance

If the server crashes, you would need to reconnect and start a new signalling session (if you need further signaling).

# Group messaging

Todo