## Preface
- In the beginning you had a friend with "The Killer App&trade;" (_TKA_), and it was good.  Its glory is trapped in a offline development laptop (problem).  Luckily you can help.

## Solution Functional Spec
- A runtime platform is needed to host _TKA_ that utilizes [[functionality themes|Functionality-Themes]].  Hands-off, lights-out, self-healing to the greatest extent.
- The integration test pass condition is being able to access the app from the public internet.  
- Emphasis is on the "expedient" attribute of smooth since you are doing this in your spare time.

## Solution Technical Spec
- Build a AWS based runtime platform with these selected tools:
![Roadmap](https://github.com/majway27/Smooth_Operator_Cookbook/blob/master/roadmap-startup-awsnative.png)

### [[BH-Chapter1 "In The Beginning"|BH Chapter1]]
- Create a c9.io account
- Setup AWS CLI in c9
- Create an AWS account (MFA, IAM)
- Finish CLI Setup
### [[BH-Chapter2 "That New VPC Smell"|BH Chapter2]]
- VPC
- EC2
### [[BH-Chapter3 "Oh Danny Boy, The Pipes, The Pipes Are Calling"|BH Chapter3]]
- CodeCommit
- CodePipeline
- CodeDeploy
### [[BH-Chapter4 "Elastic And Fantastic"|BH Chapter4]]
- ELB
- Autoscale
- Certificate Manager
- Domain/DNS
- Route53
### [[BH-Chapter5 "Eye In The Sky"|BH Chapter5]]
- PaperTrail
- Cloudwatch
- Slack
- UptimeRobot
- OpenVPN
### [[BH-Chapter6 "Testing, 123"|BH Chapter6]]
- Selenium or Cucumber
