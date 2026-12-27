Day 08 – Behind Every Door
Event: TryHackMe Advent of Cyber 2026
Room: https://tryhackme.com/room/directorybruteforcing-aoc2026-x8fj2k4rqp 
Difficulty: Easy


Overview
In this room we learn about directory brute-forcing and how websites can contain hidden pages and folders that are not linked directly on the website. Then we use an attack bot and Gobuster to search for hidden directories and files on a website and discover an exposed configuration file.

Learning Objectives\
- Explain what a "hidden" web page or folder is
- Understand what directory brute-forcing means
- Use a brute-forcing tool to discover hidden pages on a website
- Find an exposed config file and use it to log into an admin panel

Tools Used
| Tool     | Purpose                                                                                                                       |
|----------|-------------------------------------------------------------------------------------------------------------------------------|
| Gobuster | Takes a target website and a wordlist and tries different directory and file names to find hidden resources on the website.   |



Methodology
1. Exploitation / Investigation
After copying and pasting the URL for The Wareville Gazette website, I opened my terminal and ran the following command:
    `gobuster dir -u http://10.66.135.182 -w /usr/share/wordlists/dirb/common.txt`

This command used Gobuster to search for hidden folders and files on the website located at http://10.66.135.182 using the entries in the common.txt wordlist.

2. Results
I found an entry for config.env and visited it by pasting http://10.66.135.182/config.env into my browser. The webpage displayed a username and password, which I used to log in to The Wareville Gazette website as an administrator.



Key Takeaways
- There are three common HTTP status codes that Gobuster can return:
  - 200 OK means the server successfully returned the requested resource.
  - 301 Moved Permanently means the requested resource redirects to another URL.
  - 403 Forbidden means the server understood the request but refused to allow access to the resource.
- Storing configuration files in a publicly accessible directory creates a serious security risk because they may contain sensitive information such as usernames, passwords, and other credentials.
- Directory brute-forcing uses a wordlist to test different directory and file names to discover resources that may not be linked directly on a website.



Additional Notes
- It is important to remember that if you hide something, someone will eventually find it. Just because something is hidden doesn't mean it is safe. It is important to require users to log in before allowing them to access sensitive information. You should also clean up after yourself by removing backup and leftover configuration files so they aren't sitting in a publicly accessible folder.



-----------------------------------------------------------------------------
Writeup created as part of my Advent of Cyber 2026 learning journey.