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
1. We will need some underlying dependency pieces, namely a        
### test (20m)
1. test
    
### Wrap up (10m)
1. test
   
### Review (5m)
- test

### [[Continue to Chapter 4|BH Chapter4]]