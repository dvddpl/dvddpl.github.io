---
#articleId: 531383
title: "Stupid Bash! Stupid me! Comparing Strings in Bash"
published: true
description: "A stupid bug that took me a while to spot. "
tags: mistakes debugging beginners codenewbie
background: /assets/g30fgnmauagjgik5acm9.png
canonical_url: https://dev.to/dvddpl/stupid-bash-stupid-me-comparing-strings-in-bash-21jd
---

I usually don't write bash scripts. If use the terminal often to run AWS ClI commands, but if I need logic or something a bit more complex I'd rather go for a tiny NodeJs file.

It feels more natural to me, more readable and [I can debug](https://dev.to/dvddpl/the-biggest-advice-i-could-give-to-another-developer-3jme) what is going _wrong_.

Sometimes though I have to touch old bash scripts used for continuous integration.  Like today. Well, it was actually a YAML file used to run GilabCI Pipelines, but [the job script contained a bash script](https://forum.gitlab.com/t/how-make-a-if-statement-in-the-ci-file/40088/2), that wasn't working.


```
if [$CI_PIPELINE_SOURCE == "schedule"] && [[ -z "$STAGE" ]]; then
 # collapsed multi-line command
```

This condition was giving an error, which was swallowed by the CI giving a successful job, but with an, of course, unexpected behavior.

```
27/bin/bash: line 118: [schedule: command not found
```

I remembered that there was something about **Single Brackets or double Brackets** so I immediately changed that to 

```
[[$CI_PIPELINE_SOURCE == "schedule"]]
```

Nope.

Then I remembered there was something about **Wrapping Variables in Quotes** therefore I changed to 

```
[["$CI_PIPELINE_SOURCE" == "schedule"]]
```

Nope.

I checked [the docs](https://tldp.org/HOWTO/Bash-Prog-Intro-HOWTO-6.html) and [Stackoverflow](https://stackoverflow.com/a/2237103)
[After googling](https://dev.to/dvddpl/often-your-solution-is-one-more-google-search-away-574a) and trying to mix and match, Single Equal / Single Equals / Quotes in every possible allowed combination I was left staring at the script and at the StackOverflow example for a while. **Until it struck me.**

The space. 

T h e      f r e a k i n g      **m i s s i n g    s p a c e**

```
if [[ $CI_PIPELINE_SOURCE  == "schedule" ]] && [[ -z "$STAGE" ]]; then
```

![tableflip](/assets/9e665a9f89-giphy.gif)


I just repropose here the [Stackoverflow explanation](https://stackoverflow.com/a/2237103) as my own reminder

## = || == ?

Bash allows == to be used for equality with [ (but this is not standard)

![single or double equals?](/assets/sj6uxzis37rg07tbdc8j.png)


## To quote or not to quote?
Always wrap your variables with quotes, because if it is empty, your Bash script would encounter a syntax error. (_Not because it would try to compare something with a null value, but because the syntax itself would be kind of broken._)

![invalid equality](/assets/tu9frrw5y109z6qll6a1.png)


Hope it helps.