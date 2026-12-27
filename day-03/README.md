Day 03 – Gone Phishing
Event: TryHackMe Advent of Cyber 2026
Room: https://tryhackme.com/room/phishing-aoc2026-o2380uhfet  
Difficulty: Easy



Overview
In this room we learn about phishing and how attackers use social engineering to trick people into giving away information or clicking malicious links. Then we examine different emails and practice identifying phishing attempts by looking for suspicious links, misleading offers, and other warning signs.

Learning Objectives
- Figure out how to spot if a message is real of phake
- Learn why phishing works and the different techniques that make it work

Tools Used
|              Tool            |                    Purpose                        |
|---------------------------   |---------------------------------------------------|
| Simulated Phishing Emails    | Give you familiarity with common phishing tactics |



Methodology
1. Initial Enumeration
The first site in the room to visit takes you to an email which you must identify as either real or phake. The screenshot of the site is depicted below and in it we can clearly see multiple red flags. There is a timer which is counting down and there is an offer that seems too good to be true which is heavily emphasized by listing off some of the stats pertaining to the iPhone.

2. Exploitation / Investigation
The second site in the screenshot takes you to a page with eleven emails that you must sort through, marking the correct ones as phishing. Some of the emails had links which you could hover over to see the full link address.
 
3. Results
Once you finish sorting through all eleven emails, without making two mistakes, you are presented with the flag.



Key Takeaways
- There are three techniques that phishing uses: authority (where the attacker pretends to be someone who has more authority than the victim, for example their boss at work), urgency (where the attacker creates an imaginary time crunch that forces the victim to act fast), and a tempting offer (an offer which almost sounds too good to be true)
- Phishing is under the general category of social engineering because it targets the people aspect of technology so rather than hacking a system the attacker is hacking a person



Additional Notes
- Phishing can seem like something that only old people would fall for, but attackers are always adapting and therefore we must also always be adapting. Recently I have come across a technique where attackers will change the m in a link address to an r and an n like this: rn, which looks a lot like an m. It is important to never write something off because you don’t think it could ever happen to you. Attackers will do anything to get their hands on your personal information and money and you just might find yourself falling victim to them one day.



-------------------------------------------------------------------------
Writeup created as part of my Advent of Cyber 2026 learning journey.