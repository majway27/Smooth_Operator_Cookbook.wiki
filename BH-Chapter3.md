# Chapter 3
## Preface & Notes
- **(EN)** Here we build out the start of our CI (continuous integration) mechanism, which is a pretty big deal.
- **(Spec)** Strategically, this fits into our [[Functional Spec item|Bootstrap-Hero-Cookbook#Solution Functional Spec]] as supporting "Hands-off, lights-out..", and primarily the [[functionality theme of Runtime - CI|Functionality-Themes#runtime]].
- **(Debt)** test
- ($) 
- (!) 
## Oh Danny Boy, The Pipes, The Pipes Are Calling
### Intro (15m)
1. At a very high level, our approach to solving for CI is going to look like this:
    1. (CodeCommit) A repo checkin occurs, updated assets are now ready for release.
    1. (CodePipeline) CodePipeline acts on the CodeCommit checkin event, it "grabs" the new assets and triggers CodeDeploy to deploy the assets on a node.
    1. (CodeDeploy) CodeDeploy runs through a preconfigured installation process to release and run the updated assets.
       
### Elastic Compute Cloud (EC2) (20m)
1. Ultimately, our goal is to stand up a runtime platform.  At a minimum that means a vpc and a compute resource.  We will create an EC2 instance.
    - We'll need an AMI for our EC2 instance.  For testing purposes, let's use a generic Wordpress with onboard db.  At the time of this writing ami-a9222cbf was a us-east-1 AMI ID for [WordPress AMI](https://aws.amazon.com/marketplace/fulfillment?productId=7d426cb7-9522-4dd7-a56b-55dd8cc1c8d0&launch=manualLaunch).
    
### Wrap it up (10m)
1. Success - let's finish by tearing down the EC2 instance, since it is the only part of our work that will incur cost.  You'll need the instance-id from above again:
    - `aws ec2 terminate-instances --instance-ids "i-0c32e29777ad892d4"`
      > { "TerminatingInstances": [ { "InstanceId": "i-0c32e29777ad892d4", .. **"Name": "shutting-down"**
   
### Review (5m)
- We now have a functional, basic virtual private cloud, congratulations!

### [[Continue to Chapter 4|BH Chapter4]]