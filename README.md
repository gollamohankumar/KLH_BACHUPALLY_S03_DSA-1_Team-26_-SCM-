# KLH_BACHUPALLY_S03_DSA-1_Team-26_-SCM-
Project Title: SafeChat: Message Moderation

Team No: KLH/DSA-1/S03 /T26

Team Member Names & ID Numbers:

2620030537 - G.Mohan Kumar
2620080051 - G.Nitish Reddy
2620030583 - SWARAJITH CHOUDARY

Supervisor's Name: Dr. Madhavi Karumudi

Abstract:SafeChat is a message moderation system that screens chat messages for harmful or abusive content before they reach other users. Each incoming message is normalized (case folding, punctuation and extra-space removal) and tokenized, then checked against a set of banned terms and common obfuscated spellings. Messages that break the rules are either blocked or have the offending words masked, and the user is told why the message was withheld. Every moderation decision is logged so that flagged content can be reviewed later. The project focuses on a simple, transparent pipeline that is fast enough to run inside a live chat flow, and it is designed so that a more advanced classifier can be plugged in later without changing the rest of the system.
