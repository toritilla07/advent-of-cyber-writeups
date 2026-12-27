Day 01 – Who’s Home
Event: TryHackMe Advent of Cyber 2026
Room: https://tryhackme.com/room/useraccounts-aoc2026-cynuneio91 
Difficulty: Easy


Overview
In this room we learn about Windows user accounts, the difference between the different accounts, and how to monitor the activity on those accounts. Then we use Local Users and Groups and the Event Viewer to investigate user accounts, identify suspicious activity, and find evidence of an unauthorized account.

Learning Objectives
- Understand what an operating system does and why it keeps track of user accounts
- Tell the difference between standard user and administrator accounts, and explain how groups and built-in accounts fit in
- Use Local Users and Groups and Event Viewer to review accounts, account creations, and logins
- Spot a suspicious account and disable it

Tools Used
|           Tool            |                                               Purpose                                     |
|---------------------------|-------------------------------------------------------------------------------------------|
| Local Users and Groups    | Shows every account on the machine, including what groups the users/accounts are apart of |
| Event Viewer              | Shows important events with a corresponding Event ID                                      |



Methodology
1. Initial Enumeration
The first thing I did in this room, once I clicked the View Site button was to investigate the accounts present on the machine by looking in Local Users and Groups. I found that there were 7 users and all of them were members of the Users group, except for McSkidy_Admin who was an Administrator, Guest who was a Guest, svc_backup who is apart of the Backup Operators Group, vihari who was an Administrator, and Administrator who was also an administrator.

2. Exploitation / Investigation
After seeing all of the Users present on the machine, I went into the Event Viewer and filtered for the Event ID 4720 in order to see if any of the Users had accounts that were recently created. Vihari had created a new account named holly and another one named buzz, but this was not automatically suspicious since Vihari is a part of the IT department. The administrator user had created a new account named betti_user. Then, since the challenge instructions said that any login between 18:00 on November 30th and 08:00 on December 1st is suspicious I filtered the Logs again by Event ID 4624 and saw that there were several logons between these two dates.
 
3. Results
When looking at the accounts that logged in during the two dates, most of them were Vihari carrying out backups and doing IT work while everyone was out of office. However, there was a logon from Vihari that coincided with around the same time that the betti_user account was created and granted Administrative privileges. The betti_user account was then logged into which is very suspicious. This led me to believe that the betti_user account should not be present on the machine so I then disabled account and got the final flag needed for the room.



Key Takeaways
- Standard Users get an account in order to be able to use apps and manage files, however they can’t change settings, disable other accounts, or change how the machine is set up
- Administrative users can do all the things standard users can do, plus the things they can’t do. They can change settings, create AND disable other accounts, change how the machine is set up, and more
- Windows record events as they happen in the Event viewer using an Event ID to identify each one. Event ID 4720 means a user account was created and Event ID 4624 means an account was successfully logged into



Additional Notes
- It is important to keep track of who has elevated privileges and what they are doing with those privileges. This past semester I participated in an Incident Response Competition in which there were many suspicious users who would keep appearing on my team’s machines because the Red Team had gained root(administrator) access to our machines and could therefore do pretty much whatever they wanted. This meant that for every unauthorized user account we disabled ten more would pop up in their place. All this to say that it is important to always be checking the logs to make sure there is no suspicious activity going on.

-----------------------------------------------------------------------------
Writeup created as part of my Advent of Cyber 2026 learning journey.