> Network Address Translation

1. What is the main purpose for implementing NAT on a network?
* The idea of NAT is to allow multiple devices to access the Internet through a single public address.
2. At what layer of the OSI model does NAT happen?
* Network Layer
3. What happens to packets when NAT runs out of addresses in the pool of available IPs?
* The packets will be dropped and an Internet Control Message Protocol (ICMP) host unreachable packet to the destination is sent. 
4. What disadvantage does using NAT pose for routers?
* Translation results in switching path delays. 
* Certain applications will not function while NAT is enabled.
* Complicates tunneling protocols such as IPsec. 
* The router being a network layer device, should not tamper with port numbers(transport layer) but it has to do so because of NAT. 

## Things I want to know more about
* How often is NAT used? 
* How hard is it to troubleshoot NAT issues?