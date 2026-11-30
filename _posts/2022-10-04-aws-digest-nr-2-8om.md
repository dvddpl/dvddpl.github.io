---
#articleId: 1198824
title: "AWS Digest nr. 2"
published: true
description: "List of interesting articles and resources I read in the past week(s)"
tags: aws techlead serverless softwaredevelopment
background: /assets/7mz35amlh2s3rd6op1bf.png
canonical_url: https://dev.to/aws-builders/aws-digest-nr-2-8om
---

### Guaranteed event ordering when using Amazon EventBridge as your Enterprise Service Bus 

Another [great post from Lee James Gilmore](https://leejamesgilmore.medium.com/guaranteed-event-ordering-when-using-amazon-eventbridge-as-your-enterprise-service-bus-ca7a2b62afea) who continues his series about **Serverless Architecture Layers** and **Serverless Domain Driven Design**. 

![EventBrigde - Serverless DDD](/assets/2ez6xd9lck1zo0yud82a.png) 

Very long and very detailed, Absolutely a must read if you are building something complex that envolve communication about different services within a big organization. 


### Build a CQRS event store with Amazon DynamoDB

Speaking of **DDD** and **Command query separation**, [this blog post](https://aws.amazon.com/blogs/database/build-a-cqrs-event-store-with-amazon-dynamodb/?trk=global_employee_advocacy&sc_channel=sm&advocacy_source=everyonesocial&es_id=f343731036) from AWS give a good overview about how to build an application that uses CQRS and different DynamoDB tables ( to handle _events, aggregates and materialised views_).

![CQRS](/assets/rtcsubj12yxn9tt2xtju.png)


### The Cloud Skills Gap
Not really about AWS services and useful tips, but I found [this article](https://www.jeremydaly.com/lets-talk-about-the-cloud-skills-gap/) - written by Jeremy Daly - very interesting.

> I’ve been working with AWS since 2009, back when there were just a few services. Today, Amazon has over 250 services, and I’d guess that I’m proficient with less than 10% of them, and even that might be an exaggeration.

Imposter Syndrome is always there to remind us how little we know, but remembering that even such a well-known serverless advocate, just scratched the surface of the appalling number of available services is somehow reassuring. 


### Aurora Serverless V2
And to conclude with something simpler, a video, rather than a mega post, about the new features of Aurora Serverless V2. 

<iframe width="560" height="315" src="https://www.youtube.com/embed/qHk-ZFOJa8U" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>