# Aws-VPC

## 📌 OVERVIEW
 A step by step **VPC** guide that demonstrate how to create, configure, and cleanup EC2-VPC on AWS, using the cloud shell.

## 📑 Table of Content
- [📌 OVERVIEW](#overview)
- [🏛️ Architecture](#architecture)
- [🚀 Objective](#objective)
- [📝 Prerequisites](#prerequisites)
- [⚙️ Steps Performed](#steps)
    - Launch the AWS Management Console.
    - Launch a VPC with one public and one private subnets.
    - Create two route table and associate  each one to each subnets.
    - Attach an internet gateway to the VPC and a NAT gateway to the private subnet.
    - Launch a Linux instance into this VPC and attach the subnet.
    - Test the network connectivity.
    - Cleanup.
- [🔐 Key Concepts Learned](#key)
- [💡 Outcome](#outcome)
- [📚 Tools Used](#tools)
- [👨‍🏫 Author](#author)




##  🏛️ Architecture
This Project follows secure configuration of an EC2-VPC logically isolated from other virtual networks in the AWS Cloud. We specify an IP address range for the VPC, add subnets, add gateways, and associate security groups.
    
- User interaction: Interact with the VPC using the AWS Console or Cli.
 - VPC Configuration:
    - VPCs and subnets
    - Default and nondefault VPCs
    - Route tables
    - Access the internet
    - Access a corporate or home network
    - Connect VPCs and networks
    - AWS private global network
 - Automation: VPC configuration automates logically.
 ``` 
    VPC
    ├── Internet Gateway
    ├── Route Table
    │   ├── Public Subnet
    │   └── Private Subnet
    ├── NAT Gateway
    └── EC2 Instance
```
<hr style="border: 2px solid grey;">

## 🚀 Objectives
- Create a VPC with public and private subnets.
- Configure route tables and gateways for internet access.
- Launch an EC2 instance within the VPC and test connectivity.
- Clean up resources to avoid unnecessary costs.




![VPC-only](images/vpc-only.png)
