# Chapter 1
## In the beginning
### Create a c9.io account/workspace
1. Name/Description, whatever you want
1. Private, Ruby workspace
### Setup AWS CLI in c9
1. sudo apt-get install python3.4
1. sudo apt-get update && sudo apt-get install -y python-pip libpython-dev python-dev
1. sudo pip install awscli --upgrade
### Create an AWS account
1. IAM
- Create a non-root user for ops work in GUI
    - example _User Name:_ majway-admin
    - _Console Password:_ Generate nasty password in lastpass, set here.
    - Programmatic access and AWS Management Console access, Don't need a password set on first login.
- MFA the root account
- Create a friendly sign-in link (https://majway27-2.signin.aws.amazon.com/console)
- Add a user, full admin perms.
