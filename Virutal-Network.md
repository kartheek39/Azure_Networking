What is Azure Virtual Network?
It is a representation of the on-premises network on the cloud. It helps us logically isolate the Azure cloud network dedicated to our subscription. It helps us to manage and provision virtual private networks in Azure, link the virtual networks with other virtual networks in Azure, or with on-premises IT infrastructure and networks that help us create hybrid or cross-premises solutions. 

Each virtual network we create has its own Classless Inter-Domain Routing (CIDR) block and can be linked with other virtual and on-premises networks of the CIDR blocks that do not overlap. We also have control of DNS server settings and segmentation of the virtual networks into the subnets.

How Does Virtual Networking Work?
Virtual networking is used to make a connection between resources and services within the Azure cloud environment. Virtual networking is like an isolated environment Like It can offer capabilities like private IP address space, network security groups, and routing tables apart from your on-premises network.

How Virtual Network Works in Azure:

Virtual Networks: Virtual network is a logically isolated network where we maintain our virtual machines and other resources.
Subnets: Subnets are part of a virtual network where we can group all of them based on our requirements like functionality, security, and based on other requirements. With the subnets, we can control the incoming traffic to our application. 
Routing: Routing is used to direct the traffic between virtual machines and resources placed in a virtual network.
VPN and Express Route: We connect to a virtual network in Azure from on-premises in two ways by using VPN(Virtual Private Network) for secure connection or we can use Express route for dedicated private connection.