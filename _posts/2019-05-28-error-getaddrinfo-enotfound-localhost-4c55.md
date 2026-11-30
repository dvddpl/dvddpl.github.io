---
#articleId: 114990
title: "Error: GetAddrInfo ENOTFOUND localhost"
published: true
description: "how to fix localhost not found issue from node app and exit vim"
tags: beginners coding node vim
background: /assets/1778c7e580-opi8lj34jncub2nqb4a7.png
canonical_url: https://dev.to/dvddpl/error-getaddrinfo-enotfound-localhost-4c55
---

I am dropping this here as a reminder for my future self and for anyone that might encounter this weird error.

At work we are using nodejs and serverless framework to build a backend application.  
To test it we just run it locally with 
```
sls offline start --port 3001
```

Today, a colleague who was working remotely asked me if I could run the app locally because he was getting this error: 
![Error GetAddrInfo ENOTFOUND localhost](/assets/73271b21be-94orzh0du54wdhvfmp8j.png)

The info we found googling were mostly related to Webpack or Angular, which we are not using but had in common some problems in the configuration of etc/hosts.

Confronting that configuration on my workstation and his laptop at home, I had:
![](/assets/db395a17a9-zkpfdsetinvxui60utnt.png)
where his contained info about OpenVN Client SSL but nothing about localhost.  Probably when he configured the VPN to work remotely he overwrote the previous content, he added to his file this one line:
```
127.0.0.1 localhost
```
and everything started to work.

Additional tip:
- To edit the file:  go to home directory ( ```cd ~```) and open vim  ```sudo vi /etc/hosts``` then press I and start editing the file.

![exiting vim](/assets/adf05f49a1-9m0zc89irdd23fkqi6b1.jpg)

- To save and exit vim: press ESC then ```:wq```  or ```:q!``` if you just want to exit without saving.
More [cheatsheets here](https://devhints.io/vim)