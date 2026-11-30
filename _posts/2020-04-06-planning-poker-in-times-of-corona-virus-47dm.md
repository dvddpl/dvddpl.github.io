---
#articleId: 296395
title: "Planning Poker in times of Corona Virus"
published: true
description: "an alternative to physical planningpoker cards."
tags: estimates productivity agile programming
background: /assets/6t1gffkuvyfo6k1kqyc7.png
canonical_url: https://dev.to/dvddpl/planning-poker-in-times-of-corona-virus-47dm
---

In our team, we always made estimates with [poker cards](https://dev.to/dvddpl/do-you-play-planning-poker-4f9f).
Recently, due to the social distancing measures against Covid19, we are all working remotely.
When the time for our first online estimates meeting we were wondering how to do that:

> Should we just discuss the tickets in the livechat on Hangout or Zoom and give up the "secrecy" of the covered card estimate?
Should we write all at once the value in the slack channel?  
Should we download one of the many planning poker apps on our smartphone and do that with that?  How? Displaying the screen in the chat? 
Well, we could add polls in the slack channel!  Well, that's close, but way too much manual work, there must be an app for it. 

And of course there is:  [Slack Poker Planner](https://github.com/dgurkaynak/slack-poker-planner)

Just a matter of having it installed in our company workspace and we were able to quickly write the name/ticket description and everyone in the channel automatically was receiving a poll with the t-shirt sizes.
As soon as everyone voted, the result is displayed to all. 

So here we have, **Coronavirus-safe Poker Planning**!

That's a very handy solution, which is actually even **faster** than a real meeting with real cards, even though, the gambling spirit is a bit lost...

![gambling](/assets/4aeec91bd5-giphy.gif)

Our next step is having the estimate updated directly inside our Jira ticket.  I know that even before we had to manually update the ticket during the meeting and we could do the same now... but I guess there is some app to achieve that. ( for now I quickly googled [this](https://www.nextup.ai/slack-jira-integration/) ) but did not have the time to check it out. Does anyone have some tips?