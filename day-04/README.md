Day 04 – /home Alone
Event: TryHackMe Advent of Cyber 2026
Room: https://tryhackme.com/room/linuxcli-aoc2026-h0bct7wopg   
Difficulty: Easy



Overview
In this room we learn about the Linux file system and how to navigate directories using basic Linux commands. Then we investigate the machine by checking system information, examining files, and identifying a suspicious service to find the script running on the machine.

Learning Objectives
- Move around a Linux file system
- Read the contents of a file from the terminal
- Check basic system information
- Investigate a running service

Tools Used
|    Tool     |                                                                   Purpose                                                   |
|-------------|-----------------------------------------------------------------------------------------------------------------------------|
| Terminal    | Allows you to enter commands to navigate through the Linux file system, view files, and check information about the machine |



Methodology
1. Initial Enumeration
The first thing I did after connecting to the lab machine was print the working directory to find out what my current location within the file system is. Then I ran “ls -a” to see all the files, including the hidden ones and I found a file named notes.txt. The terminal prompt mcskidy@ECT01 also tells me that I am logged in as mcskidy and the name of the machine is ECT01.

2. Exploitation / Investigation
I was curious about what was in the notes.txt file so I catted the file and saw that it has a bunch of tasks listed that the user needs to do with detailed information about that thing. The file didn’t seem suspicious so I ran a couple more commands like “free -h” (this shows details about the RAM) and “df -h” (this shows disk usage). For some reason the disk space seemed to be very full so I ran “systemctl status” and saw that there was an Apache web server running which caught my attention. 
 
3. Results
After finding the web server, I navigated to the web server’s directory and found that there was a script running and not a web page and when I catted the script file I found the flag for the room.



Additional Notes
- Knowing basic commands can help you troubleshoot issues and identify potential threats running in the background of your system. I have some experience with running Apache web servers through a System Administrator class I took this past semester, however sometimes it is important to not overcomplicate things and you can easily find issues on your machine just by doing some digging around in your machine’s directories. Immediately when I saw the web server was running I wanted to visit it and poke around on the web page, but in this case a couple simple commands in the command line was all that was needed to find the threat lurking on this machine. 



-------------------------------------------------------------------------
Writeup created as part of my Advent of Cyber 2026 learning journey.