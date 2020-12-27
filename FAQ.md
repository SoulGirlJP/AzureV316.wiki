# Common Questions
  
### Q: What's the difference between [this](https://github.com/SoulGirlJP/AzureV316) and [Azure v329](https://discord.gg/ZbJ6wwH)?
**A:** This is an open source project for the (continual) development of a KMS v316-based server (by the community). It is based on an early version of the Azure v316 source code. Azure does **not** currently have a hosted version of this source code. This is in contrast with the v329 version, which is currently in closed source development, and has a test server hosted (see \#announcements in the [Azure v329 Discord](https://discord.gg/ZbJ6wwH)).  
Note: Azure v329 is being rewritten from scratch (at the time of writing), and is not ready for play. The test server is merely for internal testing.  

---
### Q: Which Java JDK version should I use?
**A:** Java 8. Refer to the [README](https://github.com/SoulGirlJP/AzureV316) for more details.

---
### Q: Do I need to set the encoding?
**A:** Yes! Azure v316 uses **Windows-949** instead of Unicode.

---
### Q: Can I use Netbeans instead of IntelliJ for IDE?
**A:** Unfortunately, no. At the time of writing, Netbeans has yet to provide support for Windows-949 encoding support.

---
### Q: What's the difference between HeidiSQL and MySql Workbench? Which one should I use?
**A:** It is entirely up to personal preference. There aren't many notable differences aside from the fact that you need to use WAMP/XAMP if you're going for the MySQL route, since MySQL Workbench doesn't host the DB, unlike HeidiSQL. The usage of either is split in the staff as well: for instance, Dipi preferring Heidi and KOOKIIE preferring MySQL.

---
### Q: Where can I download a test client (with localhost) to use for testing?
**A:** It used to be linked in the \#server-setup-guide section of the [AzureMS Discord](https://discord.gg/ZbJ6wwH)...  
The link has gone missing at the time of writing. Perhaps it may return at a later date.  
  
---
### Q: Why do I get a pop-up telling me "This client can be executed only in Korean code-page", when I try to run the client?
**A:** KMS clients require the locale to be in Korean. See [here](https://discord.com/channels/608382980183949439/608384884041580589/753463411211239585) for instructions.

---
### Q: How can I allow other people to connect to the server, if I use this source?
**A:** If you're asking this question, you probably would need to pay someone who knows how to do it, to do it for you. This open source project is mainly focused on server development; custom launcher and re-directors are beyond the scope of this project.

---
### Q: How can I add translations for players?
**A:** This open source project is mainly focused on server development. NPC dialogue (and most other server-sided text) should already be in English. English locale for the client side would probably require WZ and/or client edits, and are beyond the scope of this project.

---
### Q: How can I enable multi-clienting?
**A:** This open source project is mainly focused on server development. Client-related issues are beyond the scope of this project.

