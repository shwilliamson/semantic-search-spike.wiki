This is the first post in a series about creating apps with Amazon amplify CLI and appSync.

* [Intro](https://github.com/shwilliamson/semantic-search-spike/wiki/AWS-Amplify-with-AppSync-blog)
* [Part 1: Project setup, host site on S3, implement auth with Cognito.](https://github.com/shwilliamson/semantic-search-spike/wiki/Part-1:-Setup)
* [Part 2: Implement API and document upload functionality](https://github.com/shwilliamson/semantic-search-spike/wiki/Part-2:-Implement-API)
* Part 3: Implement semantic search using ElasticSearch and Comprehend.

## Setup
In this post we will be setting up our project with angular and the amplify CLI.  You will need an aws account, but don't worry, everything we do here will fall well within the aws free-tier plan.  You must also install node in order to gain access to npm. Now, run the commands below to install the angular CLI, the amplify CLI, and configure aws credentials.

```
sudo npm install -g npm
npm -v
 6.4.1
node -v
 v8.11.1
sudo npm install -g @angular/cli
sudo npm install -g @aws-amplify/cli
amplify configure
``` 
The amplify configure command will prompt you to sign in to your aws account and walk you through creating a new IAM user.  Use the access and secret keys for this user when prompted.  Save these credentials with a separate profile when prompted.

## Create project
First we create our angular project and verify it loads.  I recommend use of Visual Studio code for working with the project, but use whatever editor you are most comfortable with.
```
ng new semantic-search-spike
cd semantic-search-spike
npm install --save aws-amplify
npm install --save aws-amplify-angular
code .
ng serve -o
```

## Initialize project
Running the command below will initialize your project and create a root cloud formation stack for the project in aws.  Use the profile that you created previously.
```
amplify init
```
There is a change in Angular 6 that requires that the line below be added to the top of the project's polyfills.ts.
```
(window as any).global = window;
```
Another annoying setup detail is to update src/tsconfig.app.json to add "node" to your compilerOptions type field.  It should look something like this.
```
  "compilerOptions": {
    "types": ["node"]
  }
```
Now we import the generated amplify configuration into our project by adding the following to main.ts.
```
import Amplify from 'aws-amplify';
import awsexports from './aws-exports';
Amplify.configure(awsexports)
Amplify.Logger.LOG_LEVEL = 'DEBUG';
```

## Create backend services
Now that our project is configured, we can add some services in aws for authentication and hosting in S3. Add auth to the project and accept the default configuration.  When adding hosting, choose the dev (s3 only with http) option. Accept defaults for the other settings. Pushing the changes will deploy the cloud formation templates, creating a user pool in aws cognito and a bucket in S3 to host the app.  Afterwards, you can log into your aws account and see the resources in CloudFormation, Cognito and S3 that were created.  You can also see and edit the CloudFormation templates in your project under the amplify/backend folder.
```
amplify add auth
amplify add hosting
amplify push
```

## Publish your site
Running amplify publish will build the angular app and upload it to the s3 bucket that is hosting the app.  It should automatically open a browser to the site when it completes.  If the browser pulls up an error, check the outputPath property in angular.json and set it to "dist" so that the build files are placed directly in that folder (and not under a project sub-folder).
```
amplify publish
```

## Implement authentication in the app
Now it's time to add a login/registration page in our app.  This is where the amplify CLI and SDK really come together to produce results.  Let's first import the amplify module and service in src/app/app.module.ts.
```
import { AmplifyAngularModule, AmplifyService } from 'aws-amplify-angular'

@NgModule({
  imports: [
    AmplifyAngularModule
  ],
  providers: [
    AmplifyService
  ]
})
```
Now that's done, replace the boilerplate angular landing page content in src/app/app.component.html with the elements below and publish your site with `amplify publish`
```
<div id="container">
  <amplify-authenticator></amplify-authenticator>
</div>
```
Due to a styling issue [issue](https://github.com/aws-amplify/amplify-js/issues/1870) with angular and amplify, you'll need to add the snippet below to your src/styles.css for the login form to be properly styled with the default amplify theme.
```
@import "~@aws-amplify/ui/src/Theme.css"; 
@import "~@aws-amplify/ui/src/Angular.css";
```

You now should have a fully functional login form.  You can click the "Create account" and "Reset your password" text and see that it provides these forms as well.  We won't bother with css to make it look pretty, the important point here is that this thing actually works!  Don't believe me?  Fill out the form to register and you will get another form to enter a verification code.  Check the email account you used for registration and you should have an email with this code.  Enter this code in the app and you are now a verified user and can log in to the app.  When you do, you will see a little welcome message and a "Signout" link.  If you login to your aws account and visit the cognito user pool that was created, you will see that your user now exists under "Users and groups".

## Next post
In the next post we will see how to listen for authentication state changes to be notified when users login/logout and obtain the auth token to use when calling the other aws services in our app.  We will also use the amplify CLI to generate our backend graphQL endpoint from a very simple annotated schema.  This api will allow us to upload text files to S3 and link to them from records in a DynamoDB database.


