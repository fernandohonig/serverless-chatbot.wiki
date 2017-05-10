## As part of the pre-requisites to be ready for this workshop, we need you to complete these steps:

## Install nodejs > v.4.x
Depending on your operating system, you will need to download the right installer.
Check in the Node.js website [here](https://nodejs.org/en/download/) for the appropriate one.

## Install Serverless Framework 1.6.1
In order to install The Serverless Framework, we will use **npm**
The code for the slackbot we are going to implement is tested to run on this version, and we can't guarantee it will work on a future release.

Go to your command line and execute:
`npm install -g serverless@1.6.1`

Once this is complete, you can test your installation by executing:
`sls -v`

It should return: `1.6.1`

## Create or use your current AWS Account

### First-timers

If this is the first time you are interacting with AWS, we highly recommend you to create a brand new AWS Account.
Please watch the [following video](https://www.youtube.com/watch?v=WviHsoz8yHk) and create a new AWS Account, there is no need to have a paid support plan for this workshop.

### You have got an AWS Account, what is next?

* Create an IAM User
  * Login to your AWS Console, type IAM in the Search box, and click on Users.
    * Click the Add User button and type the name of the user, select Programmatic access as we need the AWS Secret Key and AWS Access Key and then click Next.
      * We won't setup any permissions for the user, and click Next: Review button.
      * Finally, click on Create User button.
      * Copy to a **secure place your Access Key ID and your Secret Access Key**. We will need it shortly.
* Create an IAM Group
  * Click on Groups on your left menu
    * Click on Create New Group button
      * Name it, e.g. Administrators and press the Next Step button.
      * Now, we need to assign a Policy to this group, select AdministratorAccess and click the Next Step button.
      * Finally, review and hit the Create Group button at the bottom.
    * Then, you need to add your previously created user to this group.
      * Click on the group name, and then the Add Users to Group button.
      * Select your user and click the Add Users button.

## Configure your AWS Keys in your working environment
Our next mission is to install the AWS CLI and configure our credentials in order for `sls` to make use of it and deploy our code into our AWS Account.

Depending on your operating system, follow the guide provided [here](http://docs.aws.amazon.com/es_es/cli/latest/userguide/installing.html)

Once installed, let's add our credentials. Type in your command line:

````
$ aws configure 
   AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE 
   AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY 
   Default region name [None]: us-east-1 
   Default output format [None]: table 
````
If you want to test you can run `aws s3 ls` and should return no errors.

## Create a Slack Team
We highly recommend you to create a new Slack Organization, but in case you already have one, and the appropriate permissions to install apps, there is no real need.

* To create a new Slack Team, navigate to this [URL](https://slack.com/create#email) and follow the required steps and make sure to note down the Slack Team URL assigned to you.

---