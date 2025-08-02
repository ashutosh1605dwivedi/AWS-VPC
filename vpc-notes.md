Introduction to VPC
  > VPC stands for Vertual Private Cloud
  > It is a service that lets me to launch AWS resources in vertual network

Before creating VPC we need to check some tasks:-
1. Signup for AWS account.
2. Verify permissions.
3. We need an IP address range.
4. Select availibility zone.
5. Plan your internet connectivity.
6. Then we can create our VPC.

To signup for AWS account 
1. We need to open portal of AWS account link - https://portal.aws.amazon.com.
2. Then we need to follow the instructions available online.
3. Then AWS sends email confrimation mail to complete singup process.

Now to verify permissions
1. Now before creating VPC we must have ermissions from IAM (Identity and Access Management for Amazon VPC and Amazon VPc policies.

Now to determine IP addresses ranges
1. Now resourses in our VPC need to communicate with each other and other resources over internet using IP addresses.
2. When we create VPCs and subenrt we needd to select IP adress range.
3. When we deploy resources like EC2 instances, they receive IP addresses from IP address range of the subnet.
4. As we choose size of our VPC, then we need to consider how many IP addreses are required.

Select Availibility Zones 
1. An AWS Region is a physical location where we actual data centers are kept which is known as availibility zones.
2. Each availibility zone has independent power and cooling and security.

Plan your internet connectivity
1. We need to plan and divide each VPC into subnets based on our connectivity requirements.
2. If we have web servers, servers that will receive traffic from client on internet,create a subnet for these servers in each availibility zone.
3. If our application recive traffic from internet then, the VPC must have connection with Internet Gateway.
4. It doesn't mean if internet gateway is attached then an instances are automatically connected to internet.
5. to attach internet gateway we must have to update subnet route table with internet gateway route table, wemust ensure that my instances have a public IP addresses and associated security group that allows traffic from internet to the application.

Now to create VPC there are three ways to create VPC:-
1. Create a VPC plus other resources.
2. Create a VPC only.
3. Create a VPC using the AWS CLI

To create a VPC plus other resourses- create VPC, subnets, and other resourses using console
1. Open the Amazon console at https://console.aws.amazon.com/vpc
2. On VPC dashboard choose create VPC.
3. For Resources to create , choose VPC and more.
4. Keep name tag auto-generation selected to create Name tag for VPC resourses.
5. For IPv4 CIDR block, enter IPv4 address range for the VPC. A VPC must have IPv4 address range.
6. IPv6 CIDR block it is optional Amazon provided CIDR block.
7. Choose tenancy, this option is used to define for if EC2 instance is launched inour VPC then it will use hardware that's shared with other AWS account or hardware which you choose for yourself, or if you choose tenancy default , then EC2 instance that is launched will use tenancy attribute specified when you launch instance.
8. For number of availibility zones we recommend it to provision at least 2 azs for production enviornment. It can customizable.
9. To configure your subnets choose number of public and private subnets. It can also be custmizable

