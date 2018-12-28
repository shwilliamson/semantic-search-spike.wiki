This is the second post in a series about creating apps with Amazon amplify CLI and appSync.

* [Intro](https://github.com/shwilliamson/semantic-search-spike/wiki/AWS-Amplify-with-AppSync-blog)
* [Part 1: Project setup, host site on S3, implement auth with Cognito.](https://github.com/shwilliamson/semantic-search-spike/wiki/Part-1:-Setup)
* [Part 2: Implement API and document upload functionality.](https://github.com/shwilliamson/semantic-search-spike/wiki/Part-2:-Implement-API)
* Part 3: Implement semantic search using ElasticSearch and Comprehend.

## Handle Authentication Events
We left off in part 1 with user sign up / sign in implemented using aws amplify.  Now, we need to handle user auth events in our app to navigate to the appropriate pages when users log in and out.  Amplify uses a pub/sub model for events via its [Hub](https://aws-amplify.github.io/docs/js/hub) module.  Let's first add upload and search components to the app.
```
ng generate c upload
ng generate c search
```
Now let's add the router in app.module.

```
import { RouterModule, Routes } from '@angular/router';

const appRoutes: Routes = [
  { path: 'search', component: SearchComponent },
  { path: 'upload', component: UploadComponent }
];

# add in the imports array
RouterModule.forRoot(appRoutes)
```
And finally add the router outlet directive in app.component.html
```
<div id="container">
  <amplify-authenticator></amplify-authenticator>
  <router-outlet></router-outlet>
</div>
```
Now we can respond to auth events by routing the app.  We'll set up the listener in app.component.ts by implementing the `onHubCapsule(capsule)` method.  We setup the Hub.listen method in the constructor and then respond to sign up / sign in events by navigating to the new upload component.
```
  router: Router;

  constructor(router: Router) {
    this.router = router
    Hub.listen('auth', this, 'authListener');
  }

  onHubCapsule(capsule) {
      switch (capsule.payload.event) {
        case 'signIn':
          this.router.navigateByUrl('/upload');
          break;
        case 'signUp':
          this.router.navigateByUrl('/upload');
          break;
        case 'signOut':
          this.router.navigateByUrl('/');
          break;
        case 'signIn_failure':
          break;
        case 'configured':
          break;
      }
  };
```
With all of this implemented, execute an `amplify publish` and visit the site to confirm that the routing behaves as expected on login.

## API

Now it's time to add a backend to our app.  We will create a graphQL api using the amplify-cli with `amplify add api`.  Choose the GraphQL option and Cognito User Pool authorization.  Name the API semanticsearchspike and allow the amplify-cli to generate a default schema under `amplify/backend/semanticsearchspike/schema.graphql`.  After you're done, open the created schema and replace the contents with this:
```
type Document @model {
  id: ID!
  name: String!
  description: String!
  file: S3Object
}

type S3Object {
    bucket: String!
    key: String!
    region: String!
}
```
Finally run `amplify push` and a cloud formation template will be executed to create the AppSync graphql endpoint.  By decorating our "Document" type with the @model annotation, a Dynamo DB table will be created to persist the object.  Also note that the Document's "file" field is a custom S3Object type.  Now, when we create a Document object, the auto-generated resolvers will persist our file in S3 and link it with the record in Dynamo DB.  This is referred to as a complex object and helps skirt the 400KB size limit for items in Dynamo DB.

We can also generate graphQL operations and typescript code in our project for the above schema by executing `amplify codegen`.  This will generate a src/graphql folder containing definitions for the queries, mutations, and subscriptions available for our Document object.  It will also create a src/API.ts file with types for use with these operations.  Note that the generated typescript API.ts file is for use only with the Amplify Graph QL client which does not seem to have out-of-the box support for complex objects.  So, we will be using the AppSync SDK graphQL client instead.

## S3 storage
Next, we will create a bucket in S3 for storing the raw documents by running `amplify add storage`.  When prompted, name the bucket "semanticsearchdocs".  We'll provide read/write access to authenticated users only.  Don't forget to follow this with `amplify push`.  When the S3 bucket is created, two roles are created and  associated with this bucket for authenticated and unauthenticated access.  These roles restrict access based on public, protected, and private [file access levels](https://aws-amplify.github.io/docs/js/storage#file-access-levels).  This is important as you must adhere to this file structure for object keys (as implemented below) when uploading documents or you will get 403s back and spend lots of time trying to sort out why.   

## Upload
Now we can start to upload documents.  As mentioned above, we will be using the AppSync SDK's GraphQL client for its complex object support.  We'll first need to add a couple npm modules to the project.
```
npm install --save aws-appsync graphql-tag
```
Next we'll add asynciterable to the lib array in the project's root ts.config to work around compile issues.
```
lib: [
...,
"esnext.asynciterable" 
]
```
Then add support for angular Forms in app.module.ts.
```
import { ReactiveFormsModule } from '@angular/forms';

  imports: [
    ...,
    ReactiveFormsModule
  ]
```
Now let's add the markup for our form in upload.component.html.
```
<div class="container">
    <h1>Upload a document</h1>
    <form [formGroup]="uploadForm" (ngSubmit)="onSubmit()">
      <div class="form-group">
        <label for="description">Description</label>
        <input type="text" class="form-control" name="description" formControlName="description">
      </div>
      <div class="form-group">
        <label for="file">File</label>
        <input type="file" class="form-control" name="file" accept=".txt" (change)="onFileChange($event)">
      </div>
      <button type="submit" class="btn btn-success">Submit</button>
    </form>
</div>
```
We'll add Bootstrap css in our styles.css to roughly style our form.
```
@import url('https://unpkg.com/bootstrap@3.3.7/dist/css/bootstrap.min.css');
```
Finally, we'll add some javascript to execute the upload in upload.component.ts.  This is really the only substantial code that has been required thus far.
```javascript
import { Component, OnInit } from '@angular/core';
import { FormGroup, FormControl } from '@angular/forms';
import * as mutations from '../../graphql/mutations';
import { Auth } from "aws-amplify";
import gql from 'graphql-tag';
import AWSAppSyncClient from 'aws-appsync';
import aws_config from '../../aws-exports';
import { NormalizedCacheObject } from 'apollo-cache-inmemory';
import { v4 as uuid } from 'uuid';

@Component({
  selector: 'app-upload',
  templateUrl: './upload.component.html',
  styleUrls: ['./upload.component.css']
})
export class UploadComponent implements OnInit {

  file: any;
  uploadForm = new FormGroup({
    description: new FormControl('')
  });

  constructor() { }

  ngOnInit() { }

  onFileChange(event){
    this.file = event.target.files[0];
  }

  async onSubmit() {
    let creds = await Auth.currentCredentials();
    let s3Object = {
      bucket: "semanticsearchdocs",
      key: `private/${creds.identityId}/${uuid()}`,
      region: "us-east-1",
      mimeType: this.file.type,
      localUri: this.file
    };

    let createDocInput = {
      name: this.file.name,
      description: this.uploadForm.value.description,
      file: s3Object
    };

    //make call with appsync sdk client
    let client = await this.getAppSyncClient();
    let result = await client.mutate({
      mutation: gql(mutations.createDocument),
      variables: {
        input: createDocInput
      }
    });

    //NOTE: The call below using the amplify graphQL client and the generated typescript models
    //      doesn't work with complex objects (i.e. file won't be uploaded to S3).
    //await API.graphql(graphqlOperation(mutations.createDocument, {input: createDocInput}));

    alert("Document uploaded.");
  }

  async getAppSyncClient(): Promise<AWSAppSyncClient<NormalizedCacheObject>> {
    let creds = await Auth.currentCredentials();
    return new AWSAppSyncClient({
      url: aws_config.aws_appsync_graphqlEndpoint,
      region: aws_config.aws_appsync_region,
      auth: {
        type: aws_config.aws_appsync_authenticationType,
        jwtToken: async () => (await Auth.currentSession()).getAccessToken().getJwtToken(),
      },
      complexObjectsCredentials: () => creds
    });
  }
}
```
The main points of interest in the code above concern capturing the raw file reference the users selects in the file picker (via the onFileChange function) and the onSubmit() function.  Note how we construct the S3Object.  There are two extra fields that aren't in the schema (mimeType and localUri).  This is part of the magic that allows the AppSync client to upload the file to S3, and also why the Amplify client doesn't work when using the generated Typescript (see commented out example of how this would work in the code above).  Also note the form of the S3Object key field which must be compatible with the file access levels defined in the S3 roles.  The getAppSyncClient function demonstrates how to construct and configure the client that we will use to make the api call.  With this client, we invoke mutate by passing in the mutations.createDocument operation generated from our schema together with the CreateDocumentInput request object.  That's all there is.  Run `amplify publish` to deploy your changes and give it a go.  You should be able to upload a text file.  Afterwards, you should see a record in your DynamoDB table and a new file in the S3 bucket.

## Next Post
In the final post, we will look at how to stream uploads to elastic search for full-text search.  Additionally, we will attempt integration with the Comprehend service for document classification and enhanced search.  This will lead us into custom resolvers to manage how data is persisted and retrieved from our graphQL endpoint.