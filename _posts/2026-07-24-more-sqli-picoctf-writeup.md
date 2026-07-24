---
layout: post
title: More SQLi picoCTF writeup
date: 2026-07-24 14:46 +0200
categories: [CTF writeups]
---
As the name of the challenge already suggested i knew this website would be vulnerable to SQL injection. After launching the site a simple login form was shown with username and password inputs. I tried a simple payload just to see what happens and the server responded with error message showing the whole sql query which confirmed it was not using input sanitization or any other method to prevent SQL injection.

*the input and it's response:*
```
username: 1'
password: 123
SQL query: SELECT id FROM users WHERE password = '123' AND username = '1''
```

Since i saw the whole query it was easy to craft an input that would log me in. I chose to exploit the password parameter since it was used in the query before username.

*injected SQL into password:*
```
username: 1
password: ' OR 1=1;--
```
*Explanation:*

1. The ' sign is used to close the first apostrophe which sets the password to an empty string
2. OR 1=1 always evaluates to true, this is used to bypass the password check
3. ; -- finishes the query and comments out everything from the original code

The final query that the server execuded looked like this:

```sql
SELECT id FROM users WHERE password = '' OR 1=1;-- AND username = '1'
```

This succesfully logged me in to the website:

![Desktop View](/assets/img/more_sqli.png)

First i thought there would be another vulnerable input in the search bar so i opened up burp suite to see how the requests are send, to maybe use sqlmap later, however after logging in to the website again in the burp browser i saw that the server responded to the request with a flag. 

This was the end for the challenge which was a little disappointing for a medium CTF level i was hoping it would take a deeper approach.