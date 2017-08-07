# Chapter 2
## Preface & Notes
- Today we'll focus on creating the "concrete floor" of our platform.
- As time permits I'll swing back around and looks at Route Tables, IGWs, etc.
- ($) A VPC is free (includes child objects like subnets, etc). 
## That new VPC smell
### Check it out (15m)
1. We get some default software defined networking stuff with our new account, let's take a look.
    - `aws ec2 describe-vpcs` 
       > {"Vpcs": [{"VpcId": "vpc-...
        - We get a default, single VPC.
    - Since we only have one VPC currently, it is the **Default**.
    - `aws ec2 describe-subnets` 
       > {"Subnets": [{"AvailabilityZone": "us-...
        - Take note of the first block's "SubnetId", we'll use that later, ex: "SubnetId": "subnet-***" 
    - `aws ec2 describe-security-groups`
       > {"SecurityGroups": [{"IpPermissionsEgress": "Ip...
        - We get a default, single SG ( **(!)** and it is W.I.D.E. open).  Take note of the "GroupId", ex: "GroupId": "sg-..
1. Create an EC2 Instance
    - `aws ec2 run-instances --image-id ami-xxxxxxxx --count 1 --instance-type t1.micro --key-name MyKeyPair --security-group-ids sg-xxxxxxxx --subnet-id subnet-xxxxxxxx`
### Review (5m)
- We now have a functional, basic virtual private cloud, congratulations!