---
layout: post
title: byp4ss3d picoCTF writeup
date: 2026-07-28 22:22 +0200
categories: [CTF writeups]
---
This web application simulated identity verification portal that accepts only image files. As i could upload files to the server my goal was to achieve remote code execution, however the server rejects any `.php` files so I had to find a way to bypass this restriction. At first i tried to send a text file with `Hello world` inside and saved the file as `picture.png`. After submitting this file the server accepted it without any error message. I found a way to upload a malicious PHP file, however I had to find a trick to execute the code inside the file despite it having `.png ` extension. That is when the first hint comes in. The hint was: 

`Apache can be tricked into executing non-PHP files as PHP with a .htaccess file.`

After researching for a bit I found that `.htaccess` is a configuration file on a directory level, so it overrides server's main configuration. In this file it is possible to tell the server to treat files with specific extensions as a different type. For my purposes I wrote the next line:

`AddType application/x-httpd-php .jpg .png`

It tells the server to treat every file with `.jpg` or `.png` extension in my directory as `php`. After this succesfully working the only thing left was to create malicious `pic.png` file that would execute code on the server.

*These were the different versions of the file i tried to get to the flag with explanations:*


```php
<?php
$output = shell_exec('ls -la');
echo $output;
?>
```
 I used    shell_exec function which executes shell code and returns the output as string, afterwards the program prints out the output. The result can be seen below.

![Desktop View](/assets/img/byp4ss3d/1.png)

This confirmed that I had access to execute code on the server as i could see the directory for my uploaded files. 

So next I looked one level above my directory to see what was in there.

```php
<?php
$output = shell_exec('cd ..; ls -la');
echo $output;
?>
```
![Desktop View](/assets/img/byp4ss3d/2.png)

As can be seen this is where the website was located, but still no flag so i moved up one more level and there it was:

![Desktop View](/assets/img/byp4ss3d/3.png)

The last thing to do was to `cat` the file to see and submit the flag.

--- 
This was an interesting level that taught me more about insecure file uploads. Another approach I could have taken was to upload a web shell that would be listening to my requests and i would just have to send commands without me changing and uploading the file each time.