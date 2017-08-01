# Chapter 1
## Notes
- We are going to shoot right past several best practices (password complexity policy, cloudwatch billing alarm, etc).  As time permits we will circle back and detail.
- ($) c9 offers a free tier, that allows one private workspace.  This works well for our purposes.
- ($) AWS offers a free tier for many of it's services.  We will only utilize free tier as we proceed in this document. 
 You must be careful as you can start to incur charges if you experiment and leave things running or start other services outside of this tutorial.
## In the beginning
### Create a c9.io account/workspace (15m)
1. Name/Description, whatever you want
1. Private, Ruby workspace
### Setup AWS CLI in c9 (5m)
1. sudo apt-get install python3.4
1. sudo apt-get update && sudo apt-get install -y python-pip libpython-dev python-dev
1. sudo pip install awscli --upgrade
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
    - **Use this non-root, admin user for all further GUI/console operations.**
    - Set Access Key ID and Secret Key values in the AWS CLI tool in c9.
### Chapter 1 Recap



