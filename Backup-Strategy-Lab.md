Deliverable 1:  
What built-in backup features does Windows offer (File History, System Image, OneDrive sync)?  
**Windows has "Windows Backups" which syncs selected folders to OneDrive. File history which allow you to have versioned file backups on an external drive. and System Image which allows you to have full disk snapshots to an external drive..**  
What are the limitations of these solutions?  
**OneDrive only allows you to have up to 5GB of storage for free, and only personal accounts work aswell. Windows Backup is also entirely internet dependent because it uses the cloud.**  
What types of data do these tools protect vs. what they miss?  
**Windows Backup covers only core user folders, settings, and browser data for Edge. Anything outside of default folders are missed and it cannot restore a full OS.**  
  
  
Deliverable 2:  
How does Time Machine compare to Windows backup solutions?  
**Time machine automatically backs everything up to a local external drive with hourly backups aswell. Windows Backup only covers selected folders and settings.**
What are the storage requirements and limitations?  
**It is recommended to use a storage device with at least twice the capacity of your Mac device, and the drive should be dedicated to Time Machine.**
  
  
Deliverable 3:  
What are the advantages of open-source backup solutions?  
**They offer full transparency, no licensing costs, and have active community support.**  
Which tools offer the best balance of features and usability?  
**Restic is the best for most people as it covers the biggest range of use cases with the most usability. Duplicati looks the best, and it also has a web-based interface and uses a cloud backend, but it's slower than its CLI counterparts.**
  
  
Deliverable 4:  
What data is included in iOS backups (iCloud vs. iTunes/Finder)?  
**iCloud backups store everything on your device that isn't already synced to iCloud, while the other options store almost all device data regardless of sync status.**
How much storage is required, and what are the costs?  
iCloud has 12TB of storage, which costs $60, and offers 5GB for free, with tiers in between that cost money as aswell.**
What happens to app data, photos, and messages?  
**Photos are excluded from iCloud backups if iCloud Photos is enabled, and messages are not included if Messages sync is turned on, so there is no redundancy.**
  
  
Deliverable 5:  
How does Android backup compare to iOS?  
**Android is much less unified and requires you to enable each individual category, like app data, and messages, etc., and it cannot back up app data itself, while Apple handles all of that in a single encrypted iCloud backup.**  
What data requires third-party backup solutions?  
**Photos and videos account for the largest amount of data and can easily exhaust the 15GB limit Google provides.**  
Are there any device-specific backup features (Samsung Cloud, etc.)?  
**Samsung Cloud covers galaxy-specific data while Samsung Smart handles full local backups.**  
  
  
Deliverable 6:   
<img width="804" height="285" alt="image" src="https://github.com/user-attachments/assets/1b24f8bd-1a2f-4bf8-b9c1-117625889434" />  
  
  
  
Deliverable 7:  
What capacity do you need based on your data volume?  
**This is highly dependent on what you are actually backing up. If it is videos or high-resolution pictures, you are going to want a larger drive, but if you are storing mobile data, you dont need such a large drive.**  
HDD vs. SSD: cost, speed, and reliability trade-offs  
**HDD is cheaper, Slower, less durable, has a higher failure rate, shorter life span, and is easier to recover if damaged.**
How often should external drives be replaced?  
**HDDs should be replaced every 3-5 years, while SSDs should be replaced every 5-7 years**  
  
  
  
Deliverable 8:  
What are the advantages of NAS vs. external drives?  
**NAS allows networked accessibility, which allows multiple users to access the storage simultaneously, unlike external drives, which can only allow a single user at a time. NAS systems also include RAID, automated backups, version control, and encryption.**  
Cost analysis: DIY vs. pre-built NAS solutions  
**You could possibly create a DIY NAS for under $200 if you use repurposed hardware and low-cost drives, while a pre-built NAS goes for about 200-600 without drives. Though the pre-built NAS is a much lower time investment for someone to learn how they work.**  
RAID configurations and their implications for redundancy  
**RAID0 has no redundancy, while RAID1, RAID5, RAID6 etc all have either 1 drive failure or more.**  
Would a NAS solution work for your needs? Why or why not?  
**Where I am right now in college I do not personally need a NAS solution but would be highly valuable to understand given my wanted career choice.**  
  
  
  
Deliverable 9:  
Do you currently use a password manager? If so, which one?  
**I do not currently use a password manager, because I physically write mine in a locked drawer.**  
If not, which service would best meet your needs and why?  
**KeePass would be the best for me as a college student because it is fully free, is encrypted, open source, and isn't connected to the cloud.**  
Is your password manager itself backed up? How would you recover it?  
**I do not use a password manager, but if I used KeePass, I would back it up to a secure external drive, possibly the cloud aswell if I saw the need. **
  
  
  
Deliverable 10:  
Which accounts currently have MFA enabled?  
**The only MFA I have are for my school account, work, and an app or two.**    
What MFA method do you use (SMS, authenticator app, hardware key)?  
**All of these use SMS**  
Do you have backup MFA codes stored securely?  
**I do not use MFA codes.**    
  
  
  
Deliverable 11:  
What are 3-2-1 backups?  
**Keep 3 copies of your data on 2 different storage media, with 1 copy stored offsite.**  
Why is each component important?  
**Multiple copies offer redundancy in case of corruption, hardware failure, etc. Multiple storage media in case of failure or damage to a device. An off-site copy is important to protect against a natural disaster or other failures.**  
What are modern variations (3-2-1-1-0 rule)?  
**3 copies in addition to the original data stored on two media types, and one offsite, plus an immutable copy and zero errors.**  
  
  
  
Deliverable 12:  
<img width="774" height="383" alt="image" src="https://github.com/user-attachments/assets/1ed97825-5f45-4d26-ba80-dd41eb3321f1" />
    
  
  
Deliverable 13:  
Do you currently have a backup strategy? (Yes/No)  
**No**  
    
  
  
Deliverable 14:  
Backup Schedule
Real-time/continuous backup: (specify what)  
**Active coursework, Browser data, SMS.**  
Daily backups: (specify what)  
**Incremental Cloud backup to OneDrive**  
Weekly backups: (specify what)  
**Full Local backup to external drive**  
Monthly backups: (specify what)  
**Full system image per 3-2-1-1-0**  

Backup Locations (3-2-1 Rule Implementation)
Copy 1 (Primary): Location and method  
**PC SSD, OneDrive folder sync running all the time for critical folders.**  
Copy 2 (Local secondary): Location and method  
**External 2tb HDD stored at home/dorm, Weekly backup that includes full system snapshot.**  
Copy 3 (Offsite/Cloud): Location and method  
**BackBlaze personal backup, handles everything outside of OneDrive folders.** 

Tools and Services
Operating system backup: (specify tool)  
**Windows backup**  
Cloud backup service: (specify which one)  
**BackBlaze personal**  
Local backup hardware: (external drive, NAS, etc.)  
**2TB external HDD**  
Mobile device backup: (specify method)  
**iCloud**  


Data Protection by Category
For each data category from Section 6B, specify:
Backup frequency
Backup location(s)
Retention period  
**Coursework | Continuous | OneDrive + External HDD + BackBlaze | Full semester  
System OS | Monthly | External HDD | Keep last 2 images.**  


Recovery Procedures
How would you recover from a failed hard drive?  
**Boot from Windows recovery media, restore from most recent full system image.**  
How would you recover from a ransomware attack?  
**Restore from last offline snapshot, Backblaze with using last non infected version.**  
How would you recover from a lost/stolen device?  
**Remotely find the device, Restore from Backblaze, OneDrive, into a new device and change all passwords.**  
What is your estimated Recovery Time Objective (RTO)?  
**Active coursework is less than 30 munutes, full system would take between 2-6 hours**  

Testing and Maintenance Plan
How often will you test restores?  
**Monthly and each semester**  
When will you review and update your backup strategy?  
**Start of each semester, and after any major incidents.**  
How will you verify backup integrity?  
**Check Backblaze dashboard, verify external drive health with a software to do that with, confirm OneDrive sync is current, and replace my external drive every 3-5 years proactively**  

