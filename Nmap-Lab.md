1. My first step was to first enter in my display filter for my IP address.  
<img width="739" height="196" alt="image" src="https://github.com/user-attachments/assets/de4f8178-010e-4027-8bce-bd30dab1fba8" />
    
  

2. My next step was to enter in the target information into zenmap and press scan.  
<img width="949" height="565" alt="image" src="https://github.com/user-attachments/assets/1dcf9458-c265-4231-b224-54401f752f71" />
    
  

3. My next step wast to choose a target range (I chose 6-8) and scan.  
<img width="944" height="563" alt="image" src="https://github.com/user-attachments/assets/c0d8152c-6f63-4fcb-9b29-77f713b71753" />
    
  

4. Deliverable 1:  
Intense scan: a scan that detects the targets OS, version, script scanning and traceroute  
Intense scan + UDP: Same as before but also scans UDP ports.  
Intense scan, all TCP ports: intense scan across all TCP ports instead of only scanning common ones.  
Intense scan, no ping: Intense scan but it skips host discovery  
Ping scan: checks which hosts are online  
Quick scan: scan of 100 most common ports  
Quick scan +: same as before but with OS and version detection  
Quick traceroute: maps the network path to the target without scanning all ports  
regular scan: scans 1000 most common ports  
comprehensive scan: scans all TCP, UDP, and has multiple discovery methods.  
  
5. After launching my scan of 6-8, Deliverable 2:  

What is the IP? 10.0.17.6  

What ports were open? 22/TCP  

What services were running on open ports? SSH  

What is the OS? Linux  

How many filtered ports were there? 0  

How many closed ports were there? 99 tcp  
  
=================  
What is the IP? 10.0.17.7  

What ports were open? 22/TCP  

What services were running on open ports? SSH  

What is the OS? Linux  

How many filtered ports were there? 0  

How many closed ports were there? 99 tcp  
  
=================  
What is the IP? 10.0.17.8  

What ports were open? 22/TCP  

What services were running on open ports? SSH  

What is the OS? Linux  

How many filtered ports were there? 0  

How many closed ports were there? 99 tcp  
  
==================  
  
For deliverable 3-4 I am unable to complete it due to no partner available. I even had Ben McKeever try to get onto a Prox VM, but couldn't.   
  
  
  
Deliverable 5:  
From what you saw, what do you believe are the top 3 security risks on the scanned systems? How would you begin to address these vulnerabilities?  
**The first and biggest concern I see is random open ports; these should be closed or filtered. The second security risk is pings responding at all, which I would configure my network not to respond to outside pings. The third big security risk is zenmap showing the OS, that is a huge security risk as it could show an attacker what vulnerabilities to abuse.**  
  
How does network scanning help both attackers and defenders? What does this tell you about regular security audits?  
**Attackers can use network scanning for reconnaissance, like open ports, OS version, etc. Defenders can use network scanning to see what on their network is visible to attackers and help them figure out how to limit attacks using the information given in the attackers reconnaissance. this tells me that regular security audits are CRUCIAL to protecting your network.**  

What are the key differences between “Quick scan plus” and “Intense scan plus UDP”, and when would you use each in a real world scenario?  
**Quick scan plus scans for common tcp ports and has basic OS detection. This is very useful for quick and lightweight scans for very initial reconnaissance. Intense scan plus UDP is very heavy however, scanning TCP and UDP ports with full detection, making it useful for reconnaissance where time isnt an immediate issue or you want more information on a target.**  
  
Why do you think some ports show as “filtered” instead of “open” or “closed”? What does this tell you about network configuration?  
**ports appear as "filtered: because a firewall or ACP is blocking the probe, and isnt responding at all. Open means that something is currently listening, and closed means the port is not reachable. If I was an attacker I could use the "filtered" ports report to know that there is a firewall blocking my probe to it.**   
  
Why is it important to only scan networks and systems you have permission to scan? What could be the consequences of doing so unauthorized?  
**Scanning networks and systems you are not authorized to scan is a direct violation of the Computer Fraud and Abuse Act. You could get criminal charges, civil liability, or even job termination if your employer is in trouble.**


