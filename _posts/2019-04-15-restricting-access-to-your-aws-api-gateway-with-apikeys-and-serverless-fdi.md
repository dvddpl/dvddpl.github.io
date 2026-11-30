---
#articleId: 94377
title: "Restricting access to your AWS API Gateway with APIKeys and Serverless"
published: true
description: "apply apikey to your endpoints to restrict user access"
tags: aws serverless rest api
background: /assets/3c68614bf9-61uu68jgdwwun0zalnxy.png
canonical_url: https://dev.to/dvddpl/restricting-access-to-your-aws-api-gateway-with-apikeys-and-serverless-fdi
---

Currently I am working on a project where a **React SPA** connects to an entirely **Serverless Backend**: some AWS Gateway, a bunch of Lambda functions and an Aurora Serverless DB.  The app is only for internal use in the company, therefore, we added AWS Cognito User Pool on top of our API ( and allow login on the frontend using [Amplify](https://aws-amplify.github.io/)). I will write a specific post on how to set up the Cognito User Pool Authorizer with Serverless framework but today I just want to quickly show how you can quickly restrict access to your API using API Keys.

Recently we got the request to extend our API and provide access to ETLs run by our DWH.  **ETL is short for Extract Transforms Load** - simply put an ETL is a script that loads data from a source, applies some transformation to the data and then loads it / saves it somewhere else. This scripts can be run manually by data scientists or more likely are run at regular intervals via cron jobs or scheduled lambda functions.

In our case, the ETLs were also run internally, but from another department that had not yet joined the Serverless adventure, therefore we could not just trigger our Lambda from their Lambda and manage everything via **IAM Role policies**. Since the ETL wasn´t triggered by a user logging into our Single Page App, we could not use the User Pool either.  
The quickest and simplest solution has been making the specific endpoint used by the ETL private and providing an API Key to the ETL owners.

This proved very very simple. 
First, we checked how to do that with the UI Console
![API Key AWS UI console](/assets/26bc55ae42-how-to-api-key-set-requirement-on-method.png) but then we implemented everything through the [serverless framework](https://serverless.com/framework/docs/providers/aws/events/apigateway/#setting-api-keys-for-your-rest-api).
As usual, all the button-clicks-and-dialogs-madness of the UI process became a very simple code configuration:

```
 my-lambda-function:
    handler: index.handler
    events:
     - http:
          path: api/my_endpoint
          method: get
          private: true
```
(Unless you need to limit and charge the usage of your API and therefore you need an [API Key and a Usage Plan](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-create-usage-plans-with-console.html), the setup consists really in just adding **private: true** to the HTTP event of your lambda.

The API Key will be generated during deploy ( you can note it down from the deploy output or `running sls info -v` afterward.

When testing locally keep in mind that **serverless offline is generating a new token every time** you run `sls offline start`. This token is print on the screen but it´s not very handy having to copy-paste it all the time when testing or debugging.

![sls offline token](/assets/8e3c42ce3e-scwlz11eqg7jtffarz22.png)
you can though use a custom token so that you don-t have all the time to grab it from the console.
What I am doing is making up a code ( ie _q12w3e4r5t_offline_token_ ) that then I pass as env variables to my integration tests or save to the Test Collections in Postman.

Just run ```sls offline start --apiKey YOUR_CUSTOM_TOKEN``` and in the console, you will see that your token is being used `Serverless: Key with token: YOUR_CUSTOM_TOKEN `

Once you have your token it is just a matter of invoking the API passing it in the x-api-key header of the request.

``` curl -X GET 
  'http://myapi/myendpoint?fromDate=2019-03-01&toDate=2019-03-27' -H 'x-api-key: YOUR_CUSTOM_TOKEN'```

In Postman you can add it under **Headers x-api-key**
(as you can see I am also using [env variables in postman](https://blog.getpostman.com/2014/02/20/using-variables-inside-postman-and-collection-runner/) so that I can save endpoints and keys based on localhost/dev/production and the request in my collection is automatically updated)
![postman variables](/assets/d3396c1cc8-7oyjwmgof65esv8xakeg.png)