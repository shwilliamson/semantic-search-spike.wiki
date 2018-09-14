# Welcome
The pace at which AWS adds new services is relentless.  To keep up, I like to periodically spike a new app to get my hands dirty with the latest and greatest of what is out there.  I was particularly impressed with the recent release of the Amplify CLI tool chain, [announced](https://aws.amazon.com/blogs/mobile/announcing-the-aws-amplify-cli-toolchain/) in August 2018.  So, I decided it was time to jump in and start a new project.

## The app
I want to make an app that is simple and straightforward, but has enough meat on the bone to touch the services I want to work with.  For this purpose, I will create an app that support upload of text documents to provide semantic, full-text search and classification of the contents.  There are a surprising number of pieces to this app, but there will be an equally surprising lack of code (as in not a lot).  

### Amplify CLI
We are going to bootstrap our app with the aforementioned Amplify CLI.  AWS has created an excellent [guide](https://aws-amplify.github.io/amplify-js/media/quick_start?platform=angular) to get setup new projects for a variety of front-end frameworks.  We will use Angular6.

This will create CloudFormation templates in our project and allow us to easily create and teardown the environment on demand.
The first piece will be an Angluar front-end that is hosted in S3.  Cognito will supply our  

## The plan
This is going to take a while, so I want to break this into a series of several posts.
1. Setup Amplify and Angular environment, host site on S3, implement auth with Cognito.


