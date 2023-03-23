> [CloudFlare](https://www.cloudflare.com/learning/cloud/what-is-a-virtual-private-cloud/)

1. How can one host within a VPC any services that need to be public?
* Launch an instance in a public subnet
* Assign a public IP address 
2. What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?
* Web servers: These are the servers that serve web pages and other web-related content to the public. 
* Load balancers: Load balancers distribute incoming network traffic across a group of servers to improve availability and reliability.
* Bastion hosts: Bastion hosts are servers that provide secure access to the private subnet of the VPC.

_The privately-accessible part:_
* Database servers: These are the servers that store data for an application or service. They are typically hosted in a private subnet.

3. What are the trade-offs of using a VPC vs traditional infrastructure?
* Scalability: Because a VPC is hosted by a public cloud provider, customers can add more computing resources on demand.
* Easy hybrid cloud deployment: It's relatively simple to connect a VPC to a public cloud or to on-premises infrastructure via the VPN. ([Learn about hybrid clouds](https://www.cloudflare.com/learning/cloud/what-is-hybrid-cloud/) and their advantages.)
* Better performance: Cloud-hosted websites and applications typically perform better than those hosted on local on-premises servers.

## Things I want to know more about

* How expensive are VPC?