This is the second post in a series about creating apps with Amazon amplify CLI and appSync.

* [Intro](https://github.com/shwilliamson/semantic-search-spike/wiki/AWS-Amplify-with-AppSync-blog)
* Part 1: Project setup, host site on S3, implement auth with Cognito.
* Part 2: Implement API and document upload functionality
* Part 3: Implement semantic search using ElasticSearch and Comprehend.

## Handle Authentication Events
Part 1 left off with us having user sign up / sign in implemented using aws amplify.  Now, we need to handle user auth events in our app to navigate to the appropriate pages when users log in.  Amplify uses a pub/sub model for events via its [Hub](https://aws-amplify.github.io/docs/js/hub) module.  We can listen to and respond to auth events as follows.



## API