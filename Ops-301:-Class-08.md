Reading

> [Computer Network - AAA (Authentication, Authorization and Accounting)](https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/)

1. Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.
* Authentication- When you go to a 21+ bar and you show your ID. This is authenticating your Identity four entry. 
* Authorization - a Driver's License gives you the authorization to operate a motor vehicle. 
* Accounting- Exercising- If you use a fitness tracker, the tracker will 'account' for all the calories burned during a workout. 

2. What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?
* The administrator should mention using the local database of the device as a backup, in the method list, to implement AAA.

3. What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.
* Network Access Server (NAS) sends authentication requests to the ACS (**Access Control Service**) server and the server takes the decision to allow the user to access the network resource or not according to the credentials provided by the user. 

> [RADIUS Concepts](https://wiki.freeradius.org/guide/Concepts)

1. What are the benefits of using RADIUS for authentication and authorization?
* Prevents cyber threats from unauthorized access to a network
* Permits remote access to network resources for remote users. 
2. What is RADIUS and what does it stand for?
* Remote Authentication Dial-In User Service- is a client-server protocol and software that enables remote access servers to communicate with a central server to authenticate dial-in users and authorize their access to the requested system or service.
3. Research: What encryption algorithms does RADIUS use?
* Challenge Handshake Authentication Protocol (CHAP)- CHAP authentication relies on the client and server using an encrypted shared secret. CHAP Authentication is considered more secure because it encrypts authentication exchanges and it can be configured to do repeated mid-session authentications.
* Symmetric encryption method- This means that private keys are used during authentication to the server. [Skillset](https://www.skillset.com/questions/which-of-the-following-types-of-encryption-is-used-by-radius-server#:~:text=Explanation,during%20authentication%20to%20the%20server.)

## Things I want to know more about
* I want to see RADIUS in real time.
* Does ACS and NAS have a time limit to authenticate a user?
* How many times can a user try to authenticate before they are locked out?