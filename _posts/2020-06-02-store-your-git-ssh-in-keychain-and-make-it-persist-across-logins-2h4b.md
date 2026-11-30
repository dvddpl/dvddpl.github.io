---
#articleId: 347903
title: "Store your git ssh in keychain (and make it persist across logins)"
published: true
description: "quick tip to tell your mac to always use your ssh key to connect to git"
tags: beginners git mac tips
background: 
canonical_url: https://dev.to/dvddpl/store-your-git-ssh-in-keychain-and-make-it-persist-across-logins-2h4b
---

Expecially during these times of remote work, I happened to be switching among different devices many times.  I found very annoying that every time I needed to run some git push or pull I was asked for my git credentials.

 I have an SSH key for that!

To use that key you need to add it to your keychain :
```
ssh-add -K ~/.ssh/[your-private-key]
```
This works pretty well, until you restart... If you are on Catalina you have to persistently store the key with a specific configuration:

```
touch .ssh/config
vi .ssh/config
--> i  ( to start typing in the file )
Host *
  UseKeychain yes
  AddKeysToAgent yes
  IdentityFile ~/.ssh/id_rsa
--> ESC (to exit from editing)
:wq  ( to save and close)
```

Credits go to [this answer on Apple.StackExchange](https://apple.stackexchange.com/a/250572) but this issue kept occurring to me and I found myself having to constantly google for it, so I decided to saving it here for future reference.