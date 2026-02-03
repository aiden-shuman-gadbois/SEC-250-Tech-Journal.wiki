1. This is the screenshot of my neighbors webpage created using IIS  
<img width="450" height="151" alt="{F53DAC99-995F-42E8-9830-780F3245E20C}" src="https://github.com/user-attachments/assets/60a7203c-ec34-43d2-b574-92700e3133e9" />
  
2. This is my screenshot of an unsuccessful connection to a neighbors html web page after port 80 has been blocked  
<img width="450" height="255" alt="{F66126D7-5153-448B-B8A8-1AB19014824C}" src="https://github.com/user-attachments/assets/5e061e50-e572-480a-a751-17f584aa65b7" />  

3.  
* (Nad1) This is the first neighbors screenshot, they only had access to read the file. When they went to write on it, they were prompted to create a save as, instead of editing the actual file.  
<img width="1133" height="773" alt="{C49D681D-E5FF-40D7-914B-7663D1780CD8}" src="https://github.com/user-attachments/assets/95020ea6-cadd-4b02-ae76-e2e79db2eea5" />
  
* (Nad2) This is the second neighbors screenshot, they had access to read AND write the file. When they went to write on it, they were able to save the file, thus editing the original file.    
<img width="1131" height="808" alt="{9FC52E79-FAFB-47B7-B34B-08DA113BBD6C}" src="https://github.com/user-attachments/assets/7dc649f6-61b0-4e0e-ab7c-077a508fc0c1" />
  


4. Below  
*  In the instance of remote desktop, you have 2 layers of security. You need a username and password, along with the original user giving permission.  
* A scenario where you could allow access through a firewall while maintaining security is not allowing access by a certain region or country, which gives certain areas access as they will have the highest likelyhood of legitimate business to attend to.  
* A user having too many permissions could have drastic consequences, as they could potentially destroy all the data within, they could export it to someone and sell the information, or rewrite some of the information to get the company in legal trouble.  
* User accounts with simple passwords could become compromised very easily, allowing access to sensitive systems. In a real production environment, you would create much stronger and more complicated passwords or even have a virtual testing environment.  
* A service I use is Amazon for online shopping; they probably use a form of RBAC for most of their data, while they hopefully use attribute-based access control for their more sensitive company information.  
