Deliverable 1  
(1): Inbound connections that do not match a rule are blocked; this is the case for all three profiles.  
(2): The default behavior is to block  
(3): It makes sense from a security perspective because anything that Microsoft did not make a rule for, most likely shouldn't be allowed  

Deliverable 2    
This is the screenshot of my newly created firewall rules  
<img width="526" height="79" alt="{DC9FD8FA-C60A-4682-B552-1961E35B14C4}" src="https://github.com/user-attachments/assets/c443263f-4c83-4af2-8d44-67bb08fdb2bb" />

Deliverable 3  
This is my screenshot of a failed RDP connection  
<img width="507" height="217" alt="{D7AD2AD1-A8F8-41EA-AAF3-43E0B5F5A232}" src="https://github.com/user-attachments/assets/aa3ab216-ed59-42bc-8df5-8317c712a961" />

Deliverable 4  
This is my screenshot from a failed ping  
<img width="336" height="99" alt="image" src="https://github.com/user-attachments/assets/4546a4b6-52e9-444d-9644-080ee2c73dcc" />

Deliverable 5  
This is the screenshot of my attack timeline table, which I created using Google Sheets  
<img width="862" height="519" alt="{DA29920A-6B7A-49BC-A480-FBA7570E877F}" src="https://github.com/user-attachments/assets/5755190e-795d-48bf-9390-285ea76b0bbb" />  

Deliverable 6  
* What activity shows up in IIS logs but NOT in Event Viewer?  
Attempts to retrieve the web server.  
* What activity shows up in Event Viewer but NOT in IIS logs?  
Login attempts  
* Which neighbor's blocked web attempts appear in your logs? Why?  
Neighbors 2, because they did not have access to the webpage.  
* If you saw 50 Event ID 4625 entries in 2 minutes, what would that indicate?  
It could indicate a potential DoS attack from only a single machine or not many machines.  
* How many failed login attempts before you'd investigate?  
A single failed login attempt is a reason to investigate.
