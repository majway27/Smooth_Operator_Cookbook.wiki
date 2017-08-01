# Chapter 1
## In the beginning
### Create a c9.io account/workspace (15m)
1. Name/Description, whatever you want
1. Private, Ruby workspace
### Setup AWS CLI in c9 (5m)
1. sudo apt-get install python3.4
1. sudo apt-get update && sudo apt-get install -y python-pip libpython-dev python-dev
1. sudo pip install awscli --upgrade
### Create an AWS account (30m)
1. IAM, Bootstrapping our CLI
- Create a non-root user for ops work in GUI, save in LastPass.  
    - **Create User** in IAM.
    - example _User Name:_ majway-admin
    - _Console Password:_ Generate nasty password in lastpass, set here.
    - Programmatic access and AWS Management Console access
    - No password set on first login.
    - **Next: Permissions**
    - Create group "admins", AdministratorAccess policy.
    - **Next: Review**.  Should show our choices.  **Create User**
    - User should be created, details shown.  Grab Access key ID, d5COvsZemng15uuzT2+8dIKbXz3nwdkNRc9yS0EN and store in LastPass


- MFA the root account
- Create a friendly sign-in link (https://majway27-2.signin.aws.amazon.com/console)
- Add a user, full admin perms.
