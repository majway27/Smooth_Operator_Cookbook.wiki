# Chapter 2
## Preface & Notes
- Today we'll focus on creating the "concrete floor" of our platform.
- ($) A VPC is free.
## That new VPC smell
### VPC (15m)
1. We get some default software defined networking stuff with our new account, let's take a look.
    - `aws ec2 describe-vpcs` 
            > {"Vpcs": [{"VpcId": "vpc-...
    - Since we only have one VPC currently, it is the **Default**.
    - `aws ec2 describe-subnets` 
            > {"Subnets": [{"AvailabilityZone": "us-...
    - Take note of the first block's "SubnetId", we'll use that later.  Ex: "SubnetId": "subnet-***",
### Review (5m)
- We now have a functional, basic virtual private cloud, congratulations!