# Let's build our ChatBot

## Create the HTML static website
In order to install our Application, we will upload a simple html page to an S3 Bucket.

## Clone this repo!
`git clone git@github.com:fernandohonig/serverless-chatbot.git`
`cd serverless-chatbot`

## Edit the serverless.yml file
* Find the `profiles:` section and add the relevant profile.
```
custom:
  namespace: ${self:service}-${self:custom.stage}
  stage: dev
  profiles:
    dev: ADD_YOUR_PROFILE_HERE
provider:
  name: aws
  runtime: nodejs4.3
  stage:  ${opt:stage, self:custom.stage}
  region: us-east-1
  profile: ${self:custom.profiles.${self:provider.stage}}
```
## Search for client_id and client_secret in Slack
We need to modify the file `serverless.yml` and add our `CLIENT_ID` and `CLIENT_SECRET` values.
* Find these variables and make the relevant changes by looking in your App Credentials section of your app in Slack


## Invoke our Function
* In order to test our functions has been deployed successfully, we will invoke using the following command:
`sls invoke -f hello` 