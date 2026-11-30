---
#articleId: 131651
title: "Parse AWS Parameter Store as JSON the quick and easy way"
published: true
description: "parse json strings configurations from aws parameter store using jq"
tags: productivity tips beginners aws
background: /assets/b464772230-h91vsx2ln3jli2i883e5.png
canonical_url: https://dev.to/dvddpl/parse-aws-parameter-store-as-json-the-quick-and-easy-way-4bbk
---

A few days ago we were wondering were to keep the credentials of our [Google Developers](https://console.developers.google.com) project allowing us to connect our React App with Cognito and Google API.
As I explained [here](https://dev.to/dvddpl/where-do-you-keep-credentials-for-your-lambda-functions-5dno) we ended up putting a JSON configuration in [AWS Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html).

In our current project we needed to access this configuration within a hook after deploy (basically, just a shell script executed at the end of `sls deploy`).
By simply running```aws ssm get-parameters --name auth-google-config``` we where getting the entire thing:

```
{
    "Parameters": [
        {
            "Name": "auth-google-config",
            "Type": "String",
            "Value": "\"{\"client_id\":\"123_your_client_id_666.apps.googleusercontent.com\",\"client_secret\":\"aBc_your_secret_666_XYZ\",\"authorize_scopes\":\"profile email openid\"}\"",
            "Version": 3,
            "LastModifiedDate": 1562138784.993,
            "ARN": "arn:aws:ssm:your_region:your_account_id:parameter/auth-google-config"
        }
    ],
    "InvalidParameters": []
}
```

as you can see the values are contain **escaped quotes**

If reading the parameter store with node, we would simply parse that into an object:

```
const value = JSON.parse(Value)
```
but how to achieve the same within a shell script?

[JQ](https://dev.to/dvddpl/tools-i-wish-i-knew-from-the-start-48kl) to the rescue! 

```
aws ssm get-parameters --name auth-google-config --query "Parameters[0].Value" 
| jq '.|fromjson'
```
Basically, we feed the result of the aws query directly into JQ and let it parse the string into an object (see the manual [here](https://stedolan.github.io/jq/manual/))

![piece of cake](/assets/1f27511bac-giphy.gif)

If you want you can play around with the fromjson ( and all the other functions and operators from JQ in their [playground](https://jqplay.org/s/duCj0FrEAt))

----
Photo by [Stefan Steinbauer](https://unsplash.com/@usinglight?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText) on Unsplash