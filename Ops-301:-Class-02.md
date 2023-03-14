For Lecture & Lab

[What is a Port Scanner and How Does it Work?](https://www.varonis.com/blog/port-scanning-techniques/)
1. What is a port?
* Handles all incoming and outgoing communication requests by an assigned port. 
2. What does a port scanner send to a port to check the current status?
* A port scanner sends a network request to connect to a specific TCP or UDP port on a computer and records the response.
3. When a port scanner sends a request to connect, what are the three possible responses? Describe them.
* Open, accepted 
* Not listening, closed 
* Filtered, Dropped, Blocked
4. What is the difference between TCP and UDP?
* Transmission Control Protocol (TCP) is a nice orderly transaction protocol: TCP sends each packet in order, complete with error checking, verification, and a 3-way handshake to confirm each packet is successful.
* UDP is a connectionless protocol, so programs that use UDP just send the data – and if you miss a packet, you will never get it again.


[Common Ports](https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/)

List and describe the ports used for the following:
* Telnet- a type of client-server protocol that can be used to open a command line on a remote computer, typically a server. Port 23 [TechTarget](https://www.techtarget.com/searchnetworking/definition/Telnet#:~:text=Telnet%20is%20a%20type%20of,out%20whether%20it%20is%20open.)
* SSH- is used for Secure Shell (SSH) communication and allows remote administration access to the VM. Port 22 [IBM Default Open Ports](https://www.ibm.com/docs/en/storediq/7.6.0?topic=requirements-default-open-ports)
* DNS- The phonebook of the Internet- Port 53
* SMTP- Send and receive email- Port 25 and 587
* HTTP- Unsecure internet communication- Port 80
* HTTPS- Secure internet communication- Port 443
* RDP- Microsoft's remote connections to other PCs- Port 3389
* Ping- uses ICMP (Internet Control Message Protocol). No ports are used. 

## Things I want to know more about

* I want to know more about port scanning.