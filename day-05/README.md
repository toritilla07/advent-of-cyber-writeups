Day 05 – Open House
Event: TryHackMe Advent of Cyber 2026
Room: https://tryhackme.com/room/osint-aoc2026-ux3m6ejgdy 
Difficulty: Easy


Overview
In this room we learn about OSINT (Open Source Intelligence) and how attackers can use publicly available information to learn about their targets. Then we investigate the Wareville Gazette website, find hidden pages and files, and use metadata to uncover information about an employee.

Learning Objectives
- Understand what OSINT is and why attackers start there
- Find pages a website did not intend you to visit
- Read the hidden details stored inside a file
- Follow a username to the person behind it

Tools Used
| Tool      | Purpose                                                                                                      |
|-----------|--------------------------------------------------------------------------------------------------------------|
| OSINT     | Stands for Open Source Intelligence. It involves collecting and analyzing publicly available information to  |
|           |learn more about a target without needing to directly access their private system.                            |
| ExifTool  | Lets you view the metadata stored in files, which can reveal information about the file and its creator.     |



Methodology
1. Initial Enumeration
After visiting the Wareville Gazette website and looking around, I found that every Wareville employee's email follows the format "firstname.lastname@gazette.thm". This makes it easier to identify employees' email addresses.

2. Exploitation / Investigation
I added the robots.txt path to the Wareville Gazette website URL in order to find directories or pages that were not linked directly on the website. I then used one of the paths listed in the robots.txt file to access a hidden webpage and downloaded a PDF of an old annual report that was available there.

3. Results
I used ExifTool to examine the PDF's metadata and find the username associated with the report. I was able to find the username "jfrostwood", which belongs to the employee Jamie Frostwood.



Key Takeaways
- Companies can unintentionally expose sensitive information through publicly accessible website directories, files, and metadata. It is important to regularly review what information is available to the public and make sure sensitive information is not accidentally exposed. This includes checking website configurations and removing unnecessary metadata from files before publishing them.



Additional Notes
- Penetration tests are an important tool for companies because they help identify vulnerabilities in both digital and physical infrastructure. I am a part of RITSEC (RIT Security Club), and one of our interest groups focuses on physical security. This is something that I think is often overlooked by the cybersecurity community. We sometimes forget that no matter how strong our encryption methods are, if someone can physically enter a building and gain elevated access to a system, they may be able to bypass those protections and access sensitive data. Physical security is just as important as digital security when protecting an organization.



-----------------------------------------------------------------------------
Writeup created as part of my Advent of Cyber 2026 learning journey.