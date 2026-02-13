1: File Upload XSS  
* My first step was to create a notepad file that contained a script that triggered an alert function. I then converted it into a html file.    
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
  
* Look at the [OWASP Top 10](https://owasp.org/Top10/2025/) site; what categories would the vulnerabilities you found fit into, if any?  
I would argue that the vulnerability I found would fit into the "Insecure Design" and "Injection" categories because of the XSS vulnerability that allowed me to execute a Google alert as a normal user.    
  
* What kind of impact could this vulnerability have?  
Scripts could be executed when the alert is viewed, which could be catastrophic.  

* How would you fix this vulnerability?  
To fix this XSS vulnerability, I would properly sanitize all snippets and make sure all attributes are properly non-omitted 
-------------------------------------------   
   
4: Stored XSS via HTML Attribute  
* My first step was to upload the script below into the "profile color" section.  
<img width="360" height="24" alt="{6D8AC81D-C072-4198-A85D-23B08854BC35}" src="https://github.com/user-attachments/assets/f39fadbd-d8bf-4c3a-bdc1-0b09229512af" />  
  
* My second step was to test if this worked by hovering my mouse over the input  
<img width="1501" height="594" alt="{EF1E52D5-62D4-42A8-AD2B-A0EF85E49AAE}" src="https://github.com/user-attachments/assets/e5bfa643-794a-4faf-9347-92d0bbb0ad5a" />  
  
  * Look at the [OWASP Top 10](https://owasp.org/Top10/2025/) site; what categories would the vulnerabilities you found fit into, if any?  
I would argue that the vulnerability I found would fit into the "Insecure Design" and "Injection" categories because of the XSS vulnerability that allowed me to execute a Google alert as a normal user.    
  
* What kind of impact could this vulnerability have?  
Scripts could be executed when the alert is viewed, which could be catastrophic.  

* How would you fix this vulnerability?  
To fix this XSS vulnerability, I would properly sanitize all snippets and make sure all attributes are properly non-omitted along with using a proper text scraper.  
--------------------------------------------

5: Reflected XSS via AJAX 
* My first step was to create a URL that looked like the following  
<img width="907" height="19" alt="image" src="https://github.com/user-attachments/assets/9dedc7b1-afef-4cc4-90c9-10c9fbf223fd" />  
  
* My second was to get an unsuspecting victim to click on this URL and when they do, my attack is complete.  
<img width="1536" height="287" alt="image" src="https://github.com/user-attachments/assets/76742750-74d9-4c51-898a-a7ffbba402d5" />  
  
* Look at the [OWASP Top 10](https://owasp.org/Top10/2025/) site; what categories would the vulnerabilities you found fit into, if any?  
I would argue that the vulnerability I found would fit into the "Insecure Design" and "Injection" categories because of the XSS vulnerability that allowed me to execute a Google alert as a normal user.    
  
* What kind of impact could this vulnerability have?  
Scripts could be executed when the alert is viewed, which could be catastrophic.  

* How would you fix this vulnerability?  
To fix this XSS vulnerability, I would properly sanitize all snippets and make sure all attributes are properly non-omitted along with using a proper text scraper and a JSON parser.  
----------------------------------------------  
6: Elevation of Privilege  
* My first step was to submit a request via the URL I created to elevate my users privaleges.  
<img width="897" height="31" alt="image" src="https://github.com/user-attachments/assets/1764b6d4-61ed-417e-a248-ff1a6b94122f" />
 
  
* After entering this URL I signed out of my account and signed back in to get a new cookie  
<img width="1513" height="386" alt="image" src="https://github.com/user-attachments/assets/b5eaef90-79c1-4f68-b03e-5fb659510971" />  
  
* My Third step was to confirm that I now was an administrator of this page, which I can confirm via the new "manage this server" option in the top.  
<img width="2329" height="260" alt="image" src="https://github.com/user-attachments/assets/cdd7b6cc-7db0-402c-8b53-07a1fc9585f1" />  
  
* Look at the [OWASP Top 10](https://owasp.org/Top10/2025/) site; what categories would the vulnerabilities you found fit into, if any?  
I would argue that the vulnerability I found would fit into the "Broken Access Control" because of the client side trust and privilege escalation
    
* What kind of impact could this vulnerability have?  
When a simple user gains access to administrator privileges this could be catastrophic, as they can do almost whatever they want with user data and the site itself  
  
* How would you fix this vulnerability?  
To fix this vulnerability, I would have server side validation to authorize requests.  
----------------------------------------------  
7: Cookie Manipulation  
* My first step is to create a new user with the following username "foo|admin|author". This game me an admins cookie, which gave this account administrator priviledges.    
<img width="1452" height="498" alt="image" src="https://github.com/user-attachments/assets/8d125341-9d28-4cd1-ad18-d32fbda9a065" />  
  
* My second step was to sign into this new user. and verify the attack had worked.  
<img width="2380" height="954" alt="image" src="https://github.com/user-attachments/assets/a7e17b4c-1434-4d76-82ad-e1c15d1cf3c2" />
    
* Look at the [OWASP Top 10](https://owasp.org/Top10/2025/) site; what categories would the vulnerabilities you found fit into, if any?  
I would argue that the vulnerability I found would fit into the "Authorization and Identification Failure" because of the weak session management and the ability to hijack sessions.  

* What kind of impact could this vulnerability have?  
When a simple user gains access to administrator privileges this could be catastrophic, as they can do almost whatever they want with user data and the site itself  
  
* How would you fix this vulnerability?  
To fix this vulnerability, I would make session ids random and not easily guessed; store session ids server side; and add cookie security flags.  

---------------------------------------------------------------  
8: Cross-Site Request Forgery (XSRF)  
* My first step was to create a URL that when clicked, submitted a request to perform an action without the user knowing (delete a snippet)  
<img width="776" height="23" alt="image" src="https://github.com/user-attachments/assets/d21b26cb-107e-4ab4-a059-2ed845756b3a" />  
  
* My second step was to lure a user into clicking this link while logged in.  
<img width="2352" height="276" alt="image" src="https://github.com/user-attachments/assets/cdf9b258-a131-4691-b1ee-b4fbf50a0a9d" />  
  
* My third step was to refresh the page to confirm it had worked  
<img width="1453" height="511" alt="image" src="https://github.com/user-attachments/assets/381e7d01-7f5f-48b8-945a-c9d02d036136" />  
   
<img width="1764" height="332" alt="image" src="https://github.com/user-attachments/assets/6ca177f9-44da-47b0-a464-ded2b38cc563" />  
  
* Look at the [OWASP Top 10](https://owasp.org/Top10/2025/) site; what categories would the vulnerabilities you found fit into, if any?  
I would argue that the vulnerability I found would fit into the "Broken Access Control" because of the lack of request validation and ability to perform unauthorized actions.  

* What kind of impact could this vulnerability have?  
Being able to perform actions on another users account without their permission or knowledge could be catastrophic for individuals and the organization that hosts the website. Users information could be deleted or even have any other action taken, and the website could lose critical information and trust.  
  
* How would you fix this vulnerability?  
To fix this vulnerability, I would implement anti-CSRF tokens to make sure requests are made by your application.  
  
-----------------------------------------------------------------  
9: Cross Site Script Inclusion (XSSI)  
* My first step was to create a html file as the following entails.  
<img width="913" height="234" alt="image" src="https://github.com/user-attachments/assets/989fa4b6-5488-4730-8864-2c87bc11ae58" />
  
* I then uploaded my html file to Gruyere.  
<img width="1681" height="405" alt="image" src="https://github.com/user-attachments/assets/8e50a11e-6235-4162-bc3c-20c3b902a7e0" />  
    
* My third step was testing to see if this attack had worked. (it had)
<img width="1681" height="405" alt="image" src="https://github.com/user-attachments/assets/a64fcaca-3319-4787-af59-e3bc12073854" />
  
* Look at the [OWASP Top 10](https://owasp.org/Top10/2025/) site; what categories would the vulnerabilities you found fit into, if any?  
I would argue that the vulnerability I found would fit into the "Broken Access Control" and "Security Misconfiguration" because of the missing security headers and insufficient access controls and insecure configurations.  

* What kind of impact could this vulnerability have?  
Users private information could be stolen and the website owners sued.  

* How would you fix this vulnerability?  
To fix this vulnerability, I would implement proper security headers, and use anti-CSRF tokens to verify users are who they claim to be.  
  
-----------------------------------------------------------------  
10: DoS - Quit the Server  
* My first step was to create a URL that made a request to quit the server, I should need to have admin permissions but I do not.  
<img width="622" height="26" alt="image" src="https://github.com/user-attachments/assets/107d3af1-3559-4fe4-9efd-f470ca849cb7" />  
  
* My second step was to confirm this had happened.  
<img width="1270" height="228" alt="image" src="https://github.com/user-attachments/assets/afeb8290-5e43-40dd-bacd-2f736e4437a6" />
  
* Look at the [OWASP Top 10](https://owasp.org/Top10/2025/) site; what categories would the vulnerabilities you found fit into, if any?  
I would argue that the vulnerability I found would fit into the "Broken Access Control" and "Insecure Design" because of the fact their is a "quit" endpoint that can crash the server, and path traversal vulnerability.  

* What kind of impact could this vulnerability have?  
The website could be taken down and become a huge loss of money for website owners. 

* How would you fix this vulnerability?  
To fix this vulnerability, I would get rid of the unsecure endpoint and implement proper access controls.
  
-----------------------------------------------------------------








