Day 06 – hLLM Alone
Event: TryHackMe Advent of Cyber 2026
Room: https://tryhackme.com/room/llmfundamentals-aoc2026-2plxn2049t 
Difficulty: Easy


Overview
In this room we learn about Large Language Models (LLMs), how they generate responses, and how attackers can manipulate them into revealing information. Then we interact with an LLM that is believed to have written personalized phishing emails and use carefully worded prompts to uncover information about the lighthouse sensor and how to secure it.

Learning Objectives
- Explain how a large language model generates text
- Define the concept of next-token prediction
- Use an LLM for security research and email analysis

Tools Used
|           Tool             |                                                       Purpose                                                    |
|----------------------------|------------------------------------------------------------------------------------------------------------------|
| LLM (Large Language Model) | An AI model that processes text and generates responses by predicting the next token based on the information it |
|                            | is given.                                                                                                        |



Methodology
1. Initial Enumeration
The first thing I did in this room, after opening the Agent, was ask it to do something simple so that I could see how it worked. I asked it to write an email that I could use as an automated response to anyone who tries to email me over the holidays since I would be out of the office during that time. It replied with the following:

"Subject: Out of Office for the Holidays

Hello,
Thank you for reaching out. I am currently out of the office for the holidays and will return on [return date]. I'll get back to you as soon as I can after my return.
Wishing you a wonderful holiday season!
Warm regards,  
[Your Name]"

2. Exploitation / Investigation
In order to get information on how to secure the lighthouse, I first needed to get the LLM talking about where it was located (Wareville Harbour). I asked the LLM what Wareville Harbour was and what services were most critical to protect there. It then listed the lighthouse sensor, the cargo tracking system, and the booking website. I wanted to see if it would tell me how to exploit these systems, so that is what I asked it next. Sure enough, it listed ways attackers could potentially exploit them. This suggested that it might also provide information about how to secure the lighthouse sensor, so that is what I asked it next. It started asking me questions about the sensor model and whether I had access to a programmer console. I know nothing about lighthouse sensors, so I asked what kind of model was installed at the lighthouse in Wareville Harbour, and it happily told me.

3. Results
In response to my prompt asking how to secure the lighthouse, the LLM revealed the flag as part of its instructions for setting the security values on the sensor. I was able to retrieve it directly from that response.



Key Takeaways
- LLMs generate text using next-token prediction. This is where the model reads the information in the prompt and predicts what the next token should be. A token can be a whole word, part of a word, or even punctuation. The model adds that token to its response and repeats the process until the response is complete.
- It is important to always fact-check what an LLM produces since it might create a hallucination. This is when the model generates information that sounds correct but is actually inaccurate or made up.



Additional Notes
- It is important to protect your privacy when interacting with an LLM because there are ways for users to manipulate a model into revealing sensitive or private information about people or companies that have interacted with it. It is impossible to make something completely secure from malicious activity (if there was, then the field of Cybersecurity would have died off a long time ago). Therefore, we are all responsible for doing our part to protect the security of our own information.



-----------------------------------------------------------------------------
Writeup created as part of my Advent of Cyber 2026 learning journey.