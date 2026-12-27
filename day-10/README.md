Day 10 – Let Myself In
Event: TryHackMe Advent of Cyber 2026
Room: https://tryhackme.com/room/sqli-aoc2026-doaxahxvpp 
Difficulty: Easy


Overview
In this room we learn about SQL injection and how attackers can use it to bypass authentication systems. Then we investigate a login page and use a SQL injection payload to manipulate the database query and gain access without valid credentials.

Learning Objectives\
- Understand what an authentication bypass is and why login pages are prime targets\
- Understand what an SQL injection is and why it's dangerous\
- Bypass a login using a basic SQL injection payload\
- Understand how parameterized queries prevent SQL injections

Tools Used
| Tool          | Purpose                                                                                                                       |
|---------------|-------------------------------------------------------------------------------------------------------------------------------|
| SQL Injection | A technique that uses specially crafted input to manipulate SQL queries and potentially access information or bypass security |
|               | controls.                                                                                                                     |



Methodology
1. Initial Enumeration
Based on the webpage, I determined that SQL injection would be a good technique to investigate as a potential way to bypass the login.

2. Exploitation / Investigation
After visiting the site, I entered the SQL injection payload `'' OR 1=1` into the username field and left the password field blank. The `1=1` portion of the payload creates a condition that is always true. If the application handles the input insecurely, this can manipulate the logic of the SQL query running behind the scenes and potentially allow access without valid credentials.

3. Results
After successfully bypassing the login page, I was shown the flag for the room.



Key Takeaways
- Authentication bypass is a way for attackers to get through an authentication system without using valid credentials. There are a few common ways this can happen:
  - Default or weak credentials are where accounts still use passwords that were never changed from their original settings. An example would be an account with both a username and password of "admin".
  - Logic flaws occur when an application does not properly check whether a user is authenticated or authorized before allowing access to a page. Attackers may also exploit improperly protected values, such as isAdmin, to make the server treat them as an administrator.
  - Session and token manipulation occurs when an attacker guesses, steals, replays, or forges the cookies or tokens used to identify and maintain a user's session.
  - SQL injection (my favorite!) occurs when an attacker provides specially crafted input that changes the logic of a database query. This can potentially allow the attacker to bypass authentication or access information they should not be able to see.
  - Parameterized queries help prevent SQL injection by separating SQL commands from user input. This makes the database treat the input as data  
  rather than executable SQL code.



-----------------------------------------------------------------------------
Writeup created as part of my Advent of Cyber 2026 learning journey.