# Chapter 1
## Preface & Notes
- **(EN)** I'm so pumped to see you here.  With analysis and design complete, the journey of a thousand steps starts with account creation and user setup.
- **(Spec)** Strategically, this fits into our [[Functional Spec item|Bootstrap-Hero-Cookbook#Solution Functional Spec]] as supporting "a runtime platform", and primarily the [[functionality theme of Runtime - Platforms|Functionality-Themes#runtime]]. 
- **(Debt)** We are going to shoot right past several best practices (password complexity policy, cloudwatch billing alarm, etc).  As time permits we will circle back and detail.
- ($) c9 offers a free tier, that allows one private workspace.  This works well for our purposes.
- ($) AWS offers a [free tier](https://aws.amazon.com/free) for many of it's services.  There are a couple ways to Shoot Yourself in the Foot&trade; (**$**) here.
    - We will only utilize free tier as we proceed in this document.
    - Charges can incur if you leave things running, start other services outside of this tutorial, or utilize free tier eligible services above their "free" limits.  Read and understand the free tier guide linked above.
## In the beginning
### Create a c9.io account/workspace (15m)
1. Name/Description, whatever you want
1. Private, Ruby workspace
### Setup AWS CLI in c9 (5m)
1. c9 bash shell
1. `sudo apt-get install python3.4`
1. `sudo apt-get update && sudo apt-get install -y python-pip libpython-dev python-dev`
1. `sudo pip install awscli --upgrade`
1. Validate install, `aws -version` should return usage information.
### Create an AWS account (30m)
1. MFA the root account
    - Account in upper right of console
    - Security Credentials
    - Click past message into Sec. Credentials
    - Multi-Factor Authentication (MFA)
    - **Activate MFA**, **A virtual MFA device**, **Next Step**
    - Install Google Authenticator, Setup via camera or entering key.  Via a different browser (ie if Chrome use Firefox, etc) test login and MFA code to validate.
    - If successful login in different browser, your all set.
1. IAM, Bootstrapping our CLI
    - Set a friendly sign-in link (https://myprojectname.signin.aws.amazon.com/console)
    - Create a non-root user for ops work in GUI, save in LastPass.  
        - **Create User** in IAM.
        - example _User Name:_ myprojectname-admin
        - _Console Password:_ Generate nasty password in lastpass, set here.
        - Programmatic access and AWS Management Console access
        - No password set on first login.
        - **Next: Permissions**
        - Create group "admins", AdministratorAccess policy.
        - **Next: Review**.  Should show our choices.  **Create User**
        - User should be created, details shown.  Grab Access key ID, Secret Key and store in LastPass
        - MFA this user
        - Validate via login in different browser.
    - **Use this non-root, admin user for all further GUI/console operations.**
### Finish CLI Setup (10m)
1. Set Access Key ID and Secret Key values in the AWS CLI tool in c9.
    - c9 bash shell
    - `vi ~/.aws/credentials`
    - Under [default] block, set aws_access_key_id aws_secret_access_key values.
    - Validate: `aws iam list-users` should return 
      > { "Users": [ { "UserName": "myprojectname-admin"..
1. Finally, let's choose a region:
    - `aws configure set default.region us-east-1`
### Review (5m)
1. c9 for a portable, highly accessible, state-retaining workspace
1. Quick AWS cli setup
1. Non-root user for tasks

### [[Continue to Chapter 2|BH Chapter2]]