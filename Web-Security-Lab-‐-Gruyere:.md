1: File Upload XSS  
* My first step was to create a notepad file that contained a script that triggered an aler function. I then converted it into a html file.    
<img width="397" height="175" alt="{97FC387D-85CE-42FB-83D2-8123DE045A97}" src="https://github.com/user-attachments/assets/f0a1f02a-f906-4838-9699-c5bfc284efb0" />  

* My second step was uploading my file into Gruyere.  
<img width="600" height="150" alt="{4DABE2E2-576D-41F3-AD7F-9E6AB08050B4}" src="https://github.com/user-attachments/assets/61708722-2516-46c4-b148-3a6ccbedda33" />  

* My final step was navigating to this site, where I was given an alert, confirming my attack was successful.  
<img width="1506" height="301" alt="{027ACD59-8C45-4D3F-AD1E-266AB9494722}" src="https://github.com/user-attachments/assets/15cf9c70-ebdb-49f5-87d7-44dd617c4d8e" />  


* Look at the [OWASP Top 10](https://owasp.org/Top10/2025/) site; what categories would the vulnerabilities you found fit into, if any?  
I would argue that the vulnerability I found would fit into the "Insecure Design" and "Injection" categories because of the XSS vulnerability that allowed me to execute a Google alert.  
  
* What kind of impact could this vulnerability have?  
Scripts could be executed when the alert is viewed, which could be catastrophic.  

* How would you fix this vulnerability?  
To fix an XSS vulnerability, I would treat all user-input as "untrusted" and "Output Encoding."
-------------------------------------------------------------------  
2:  Reflected XSS attack  
* My first step was to create a script within a URL.  
<img width="698" height="33" alt="{5FCD0742-502C-41CC-BCAB-B39DD7689F52}" src="https://github.com/user-attachments/assets/cbe8c965-1e32-4ae9-bf5e-4c54054027d4" />  
  
* My second step was to just click on the URL and search it, executing the script  
<img width="828" height="156" alt="{4879F28A-0592-4263-BCA2-E512B4A13FB6}" src="https://github.com/user-attachments/assets/6966f230-eebf-4dab-93f0-35cce5c6114b" />  


* Look at the [OWASP Top 10](https://owasp.org/Top10/2025/) site; what categories would the vulnerabilities you found fit into, if any? 
I would argue that the vulnerability I found would fit into the "Insecure Design" and "Injection" categories because of the XSS vulnerability that allowed me to execute a Google alert.   
* What kind of impact could this vulnerability have?  
Scripts could be executed when the alert is viewed, which could be catastrophic. 
* How would you fix this vulnerability? 
I would escape all user output by default and only display raw HTML.  

-----------------------------------------
3: Stored XSS  
* My first step was to upload this snippet that contained a script  
<img width="742" height="291" alt="{F9C033D0-B765-44CB-B105-20335385F8CE}" src="https://github.com/user-attachments/assets/9b7fe0cb-482b-41b3-a1ea-9750853fc680" />  

  
* My second step was to test it. When I hover my mouse over the "read this," an alert pops up on my screen, signifying that the attack worked.  
<img width="1595" height="339" alt="{20326DD5-F16E-4BA1-84D6-2AC94C3A8EEE}" src="https://github.com/user-attachments/assets/8dda2808-f4bf-4716-b09b-49410a5670bc" />  
-------------------------------------------   
   
4: Stored XSS via HTML Attribute  
* My first step was to upload the script below into the "profile color" section.  
<img width="360" height="24" alt="{6D8AC81D-C072-4198-A85D-23B08854BC35}" src="https://github.com/user-attachments/assets/f39fadbd-d8bf-4c3a-bdc1-0b09229512af" />  
  
* My second step was to test if this worked by hovering my mouse over the input  
<img width="1501" height="594" alt="{EF1E52D5-62D4-42A8-AD2B-A0EF85E49AAE}" src="https://github.com/user-attachments/assets/e5bfa643-794a-4faf-9347-92d0bbb0ad5a" />  
  
--------------------------------------------

5: Stored XSS via AJAX  


