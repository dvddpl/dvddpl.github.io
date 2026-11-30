---
#articleId: 87434
title: "Often your solution is one (more) google search away"
published: true
description: "Ask for help, google for it, learn from it"
tags: sql beginners tips
background: 
canonical_url: https://dev.to/dvddpl/often-your-solution-is-one-more-google-search-away-574a
---

Lately I had the opportunity to work on a project where we had to migrate from a **PHP + Vertica** to **nodeJS + Aurora Serverless**. 
There was a lot going on there, on which I had very little experience with. 
I watched Udemy courses, read tons of documentation and followed tutorials. I had already made a whole lot then ** I got stuck** at a weird error:

`Error: Access denied for user 'MY_USER'@'%' (using password: YES)`

![whyyy??](/assets/f5b1d982ac-giphy.gif)

Why Access Denied? I could already connect to the new DB, create all the tables - even insert single rows to them, why would the loading of the CSV files into the table fail because of credentials or permissions?

The SQL query was simple:
```
LOAD DATA INFILE '${filename}' 
INTO TABLE ${table} 
FIELDS TERMINATED BY ',' 
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;`
```
Googling for that error I found stuff on Stack overflow which pointed me in the wrong direction - user access, user creation, permissions on the tables. Then I quickly asked a colleague which, without even checking my script, simply [rephrased my search](http://lmgtfy.com/?q=Access+denied+for+user+%20(using+password%3A+YES)+LOAD+INFILE) and set me back on track.
![Let me google it for you](/assets/f27fecfc50-pv44vdb6uajedb9bv52b.gif)

As expected the solution had nothing to do with Access Denied and if i had read (more carefully) the documentation of [LOAD DATA INFILE](https://dev.mysql.com/doc/refman/5.7/en/load-data.html) i would have known that 
> if LOCAL is not specified, the file must be located on the server host and is read directly by the server. If LOCAL is specified, the file is read by the client program on the client host and sent to the server. 

![As simple as that - Jaw drop](/assets/96d3d2ddcd-giphy.gif)

Fazit: 
- [RTFM](https://it.wikipedia.org/wiki/RTFM) 
- google it ( rephrasing often )
- once you found your solution - do not only copy paste it but understand it and read more about it, otherwise you learned nothing from it
- don't be afraid to ask when you are stuck