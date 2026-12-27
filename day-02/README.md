Day 02 – Key Under the Mat
Event: TryHackMe Advent of Cyber 2026
Room: https://tryhackme.com/room/passwordsecurity-aoc2026-vo0cxhha12 
Difficulty: Easy



Overview
This room has you learn about how to make a strong and safe password and then test that knowledge by becoming an attacker and playing a game where you try to exploit weak passwords and see how defenders would stop an attacker. 

Learning Objectives
- Understand what makes a password weak or strong
- Build a strong password using known best practices
- Understand password managers and multi-factor authentication

Tools Used
| Tool              | Purpose                                                                                                           |
|-------------------|-------------------------------------------------------------------------------------------------------------------|
| MFA               | Sends a code or a link in order to make it more difficult to log into an account that doesn’t belong to you       |
| Password Manager  | Shows all passwords and for what services the passwords are for. This makes it more likely for people to choose   |
|                   | strong passwords because instead of having to remember them all they can just reference the password manager      |        




Methodology
1. Initial Enumeration
After clicking on the view site button to play the game I was presented with three levels: The Break-In, The Stalker’s Notebook, and The Spare key. 

2. Exploitation / Investigation
In The Break-In level I was presented with a password and I had to identify what the issue with this password would be. Once I had identified the issue with six passwords I was given the flag for that game. For the Stalker’s Notebook level I was given various social media posts that people had made and I had to use the information revealed in the posts to guess what their password was. This level was my favorite because it combined OSINT and password safety in order to see how an attacker could guess a user’s password without even having to hack into anything. In The Spare Key level I was given the stolen password already and I had to find what site or sites the password was used for. Unfortunately the password was used to log into the user’s email and social media account. 
 
3. Results
Many of the issues with the passwords in the game were very basic issues that easily could have been fixed if the user had taken more time to create unique and strong passwords.



Key Takeaways
- A strong password is long, complex, and unique. This means the password is at least 16 characters long and has a mix of upper and lowercase characters, numbers, and other special characters. Uniqueness is also very important because if you have a different password for every account and service you use then it makes it much more difficult for attackers to guess all of the passwords for all of your accounts.
- There are three major attack types that attackers use when trying to guess a user’s password: brute force, dictionary attack, and credential snuffing
- In brute force an attacker tries every possible character combination systematically(nowadays that means they have created an algorithm for a computer to do it for them), in a dictionary attack attackers test pre-built list of common words, phrases, and leaked passwords, and in credential snuffing the attacker can reuse a stolen username or password across multiple services because the user has used the same username and password



Additional Notes
- We are all guilty of not using strong enough passwords at some point in our lives, but there is so much technology out there that can assist us in creating and remembering the strong passwords. Instead of not doing something because you can’t do it on your own, try looking and seeing what resources are available to help you. A personal example of this is that my Dad’s facebook account kept getting hacked because the password he was using was not strong enough. The hacker kept getting into his account and posting a bunch of stock image pictures from all over France which had made my Grandma very distressed because she thought that we had traveled outside of the country without telling her. This is a very mild example of how weak passwords can disrupt a person’s life and there are much more worse ways that hackers could have disrupted my family’s lives.

----------------------------------------------------------------------
Writeup created as part of my Advent of Cyber 2026 learning journey.