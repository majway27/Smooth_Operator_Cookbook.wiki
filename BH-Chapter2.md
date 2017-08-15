# Chapter 2
## Preface & Notes
- **(EN)** Today we'll focus on creating the "concrete floor" of our platform.
- **(Spec)** Strategically, this fits into our [[Functional Spec item|Bootstrap-Hero-Cookbook#Solution Functional Spec]] as supporting "a runtime platform", and primarily the [[functionality theme of Runtime - Platforms|Functionality-Themes#runtime]].
- **(Debt)** As time permits I'll swing back around and looks at Route Tables, IGWs, etc.
- ($) A VPC is free (includes child objects like subnets, etc).
- ($) EC2 has a free tier, at time of writing 750 hours a month of t2.micro linux.  Some flexibility here, you could run 1 a month, or two, each for half a month, etc.  The instance type and hours are the things to watch.
- ($) As you play with EC2 instances, keep in mind that you automatically get charged for the full hour on startup, even if you terminate it before the first hour of runtime completes.
- (!) AMIs are region specific. 
## That new VPC smell
### Check it out (15m)
1. We get some default software defined networking stuff with our new account, let's take a look.
    - `aws ec2 describe-vpcs` 
       > {"Vpcs": [{"VpcId": "vpc-...
        - We get a default, single VPC.
    - `aws ec2 describe-subnets` 
       > {"Subnets": [{"AvailabilityZone": "us-...
        - We get 6 already setup.  Take note of the first block's "SubnetId", we'll use that later, ex: "SubnetId": "subnet-***" 
    - `aws ec2 describe-security-groups`
       > {"SecurityGroups": [{"IpPermissionsEgress": "Ip...
        - We get a default, single SG.  Take note of the "GroupId", ex: "GroupId": "sg-..
        - We need to change the source from the members of the SG to the world.  Currently, we are accepting traffic only from the same Service Group:
          > "IpPermissions": [ { **"IpRanges": [],**
          > "IpPermissions": [ { "UserIdGroupPairs": [ { "GroupId": "sg-..."
        - `aws ec2 revoke-security-group-ingress --group-id sg-... --protocol all --port all --source-group sg-...`
        - `aws ec2 authorize-security-group-ingress --group-id sg-...  --protocol all --port all --cidr 0.0.0.0/0`
### Elastic Compute Cloud (EC2) (20m)
1. Ultimately, our goal is to stand up a runtime platform.  At a minimum that means a vpc and a compute resource.  We will create an EC2 instance.
    - We'll need an AMI for our EC2 instance.  For testing purposes, let's use a generic Wordpress with onboard db.  At the time of this writing ami-a9222cbf was a us-east-1 AMI ID for [WordPress AMI](https://aws.amazon.com/marketplace/fulfillment?productId=7d426cb7-9522-4dd7-a56b-55dd8cc1c8d0&launch=manualLaunch).
    - We'll need a keypair for ec2 resources going forward.  
        - `aws ec2 create-key-pair --key-name MyKeyPair --query 'KeyMaterial' --output text > ~/.ssh/MyKeyPair.pem`
        - `chmod 600 ~/.ssh/mykeypair.pem`
    - Instance type: Currently t2.micro is free tier eligible.
    - We have the minimal inputs, let's give it a shot.  Here is an example:
        - `aws ec2 run-instances --image-id ami-a9222cbf --count 1 --instance-type t2.micro --key-name MyKeyPair --security-group-ids sg-.. --subnet-id subnet-..`
        - Grab the instance-id, looks like i-0c32e29777ad892d4
    - Validation, We'll perform two simple validations of our VPC.
        - Visit webpage hosted from our EC2 instance
            - `aws ec2 describe-instances --filters "Name=instance-id, Values=i-.." --query "Reservations[*].Instances[0].PublicDnsName"`  Example result:
              > [ "ec2-34-226-245-87.compute-1.amazonaws.com" ]
            - Hit that DNS name with a web browser.  You should get back a Wordpress landing page "user's Blog!..".
        - SSH into the EC2 instance (using public DNS above), example below:
            - `ssh -i ~/.ssh/MyKeyPair.pem ec2-34-226-245-87.compute-1.amazonaws.com`, accept key _yes_
            - SSH client should connect and give you a terminal session with "Welcome to the Bitnami WordPress.." MOTD.
            - `exit`, Close SSH client.
### Wrap it up (10m)
1. Success - let's finish by tearing down the EC2 instance, since it is the only part of our work that will incur cost.  You'll need the instance-id from above again:
    - `aws ec2 terminate-instances --instance-ids "i-0c32e29777ad892d4"`
      > { "TerminatingInstances": [ { "InstanceId": "i-0c32e29777ad892d4", .. **"Name": "shutting-down"**
    - Validate termination: `aws ec2 describe-instances --filters "Name=instance-id, Values=i-0c32e29777ad892d4" --query "Reservations[*].Instances[0].State.Name"`
      > [ **"terminated"** ]
    - ($) Terminate vs Stop.  If we stop, we can start again.  We also hang onto cost incurring dependency objects, like the EBS volume for the EC2 instance.  If we terminate, in a short while the instance and its EBS volume will be hard-deleted, no risk of incurring a charge.
### Review (5m)
- We now have a functional, basic virtual private cloud, congratulations!
- In chapter2, we looked at key service objects, like:
    - VPC subnets and security groups.
    - EC2 hosts, AMIs, access keys, and instance size.
    - Intermediate AWS CLI usage, including filtering and querying responses (results).
    - Financial aspects of VPCs and EC2 hosts.

### [[Continue to Chapter 3|BH Chapter3]]