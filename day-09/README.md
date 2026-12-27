Day 09 – Next Door Neighbour
Event: TryHackMe Advent of Cyber 2026
Room: https://tryhackme.com/room/idor-aoc2026-n8fbmwsa5v 
Difficulty: Easy


Overview
In this room we learn about IDOR vulnerabilities and how websites can accidentally allow users to access information that belongs to someone else. Then we investigate a webpage by changing a user ID in the URL to see how improper access controls can expose another user's private information.

Learning Objectives
- Understand what an IDOR is and why it happens
- Spot a number in a web address that you are allowed to change
- Read another user's private data by changing it
- Understand why hiding the number does not fix anything



Methodology
1. Initial Enumeration
The first thing I did in this room was paste the address http://10.66.135.82/account.php?user_id=54 into my web browser. It pulled up the account details for the user McSkidy.

2. Exploitation / Investigation
To see what would happen if I changed the user_id parameter to a different value, I entered the URL http://10.66.135.82/account.php?user_id=5 into my browser. The account details for the user Wendell Barlowe appeared.

3. Results
At the bottom of Wendell Barlowe's account page there was a Portal Recovery Key, which displayed the flag for the room.



Key Takeaways
- IDOR stands for Insecure Direct Object Reference. It is a type of access control vulnerability that occurs when a website does not properly check whether a user is authorized to access a specific resource. This can allow users to access information belonging to someone else by changing a reference, such as a user ID.
- A URL contains a path and can also contain query parameters. Everything before the question mark identifies the requested page or resource, while everything after it can provide additional information about what the page should display. Each parameter has a name and a value separated by an equal sign.
- Enumeration is the process of gathering information about a target. In an IDOR attack, an attacker might try changing parameter values in a URL to see whether they can access other users' information. This process can also be automated using a script.
- Two different checks happen when you make a request to a website: authentication and authorization. Authentication verifies who you are when you log in, while authorization determines what information and resources you are allowed to access based on your permissions. Being logged in does not automatically mean you should have access to everyone else's information.



-----------------------------------------------------------------------------
Writeup created as part of my Advent of Cyber 2026 learning journey.