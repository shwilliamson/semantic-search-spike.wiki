# Welcome
The pace at which AWS adds new services is relentless.  To keep up, I like to periodically spike a new app to get my hands dirty with the latest and greatest of what is out there.  I was particularly impressed with the recent release of the Amplify CLI tool chain, [announced](https://aws.amazon.com/blogs/mobile/announcing-the-aws-amplify-cli-toolchain/) in August 2018.  So, I decided it was time to jump in and start a new project.

## The app
I want to make an app that is simple and straightforward, but has enough meat on the bone to touch the services I want to work with.  For this purpose, I will create an app that supports upload of text documents to provide semantic, full-text search and classification of the contents.  There are a surprising number of pieces to this app, but there will be an equally surprising lack of code.  

### Amplify CLI
We are going to bootstrap our app with the aforementioned Amplify CLI.  AWS has created an excellent [guide](https://aws-amplify.github.io/amplify-js/media/quick_start?platform=angular) to setup new projects for a variety of platforms and front-end frameworks.  We will use Angular6 on top of a GraphQL API.  It's easy to get Amplify (the javascript SDK) confused with Amplify CLI (the toolchain).  Amplify CLI is a mostly a wrapper around CloudFormation that makes it easy to specify your infrastructure from the command line.  It distills the details of setting up services in AWS down to simple questions, from which it generates CloudFormation templates that handle the messy details.  These templates are part of your project (i.e. Infrastructure as Code) and can be manually tweaked and used to update your environment.  There are a lot of other cool features we'll explore later.

### AWS Services
Here is an overview of the services I plan to use.  AWS can feel like a zoo, so here is a glossary of what we'll be dealing with.  Since this app is just for fun, we won't bother with domains, SSL, or monitoring (the kind of stuff you get from Route53, CloudFront, and CloudWatch).

* **S3**: Object storage where static web content is hosted.  Will also store our uploaded text documents.
* **Cognito**: Service that provides user registration and authentication.
* **AppSync**: Orchestrates our serverless GraphQL API with lots of cool features.
* **DynamoDB**: NoSQL database that provides persistence for the GraphQL API.
* **ElasticSearch**: Service around lucene index for fast searching.
* **Comprehend**: Natural language processing (NLP) service that can identify key phrases and topics from text.

## The plan
This will cover a lot of ground, so I plan on making this a series of three posts.  I may make smaller posts in between if there are topics (authorization, custom lambda resolvers, dynamodb streams, notifications) that warrant further exploration.

* [Part 1](https://github.com/shwilliamson/semantic-search-spike/wiki/Part-1:-Setup): Project setup, host site on S3, implement auth with Cognito.
* [Part 2](https://github.com/shwilliamson/semantic-search-spike/wiki/Part-2:-Implement-API): Implement API and document upload functionality
* Part 3: Implement semantic search using ElasticSearch and Comprehend.


