1. Client TAP screenshot  
<img width="247" height="50" alt="{D44AEBB7-65E4-4CF5-9D37-651CB9B5F00C}" src="https://github.com/user-attachments/assets/7b255fc2-a306-4261-9b25-d37e7a8a79e9" />
  
1. Server TAP screenshot  
<img width="215" height="49" alt="{C92F2442-C1FB-49C8-8C13-7A00740B13BB}" src="https://github.com/user-attachments/assets/32704b84-9bd8-4a44-aced-20b975dcbdc4" />
  
  
2. Client symmetric key screenshot  
<img width="917" height="661" alt="{CA1C0257-F266-4CDA-9E59-417A91E08CA6}" src="https://github.com/user-attachments/assets/a0a893a4-22a3-4402-9575-22b483205f8b" />
  
2. Server Symmetric Key Screenshot  
<img width="814" height="899" alt="{431D7DB5-36C1-4C66-963D-4206C75CCEDF}" src="https://github.com/user-attachments/assets/a814ab2a-43d6-4e0c-9ffb-0a3302aeed1d" />
  
  
3. Client VPN Config file  
<img width="927" height="354" alt="{49A4560B-5E4E-429C-B87B-5DB85182069E}" src="https://github.com/user-attachments/assets/0207a118-dac0-44e4-a41c-203c795e3c26" />
  
3. Server VPN Config file  
  
<img width="895" height="345" alt="{0C96A01D-AE4B-4B39-B178-47A133C396D2}" src="https://github.com/user-attachments/assets/c8d76ed6-2b78-4cf3-b02f-ca3c6037aebd" />

  
4. Client VPN ipconfig  
<img width="1115" height="618" alt="{98682E64-1878-4C51-8DD5-F585DD803EFD}" src="https://github.com/user-attachments/assets/0d331c33-993e-419c-9a23-40157a9d9a02" />
  
4. Server VPN ipconfig  
<img width="846" height="546" alt="{70BEB34F-BD02-499A-884E-79E31571EBD2}" src="https://github.com/user-attachments/assets/bd063e4b-2272-4c29-afda-81d1255638fc" />
  
5. Client successful ping on eachothers VPN  
<img width="716" height="452" alt="{2D1C7E09-3F48-4159-86C6-4CC98C8252D0}" src="https://github.com/user-attachments/assets/58c2e800-5d5a-42e5-b58a-9ae6c893821d" />
  
5. Server successful ping on eachother VPN  
<img width="317" height="237" alt="{8D6F3AC3-61B2-4998-ABC7-1E182193BDB7}" src="https://github.com/user-attachments/assets/196f5ee2-c189-49a6-a410-47558c070d29" />  
  
  
6. VPN Log  
What time did the VPN tunnel come up? Find the line that shows that the interface was assigned the tunnel IP.  

Search for the phrase “Initialization Sequence Completed”. What does this show about the tunnel state?  

Find the bytes sent and received when the client and server pinged each other.  

Disconnect the VPN. Find the log entries from the disconnection. What is the last log entry before the process exits?  

On one of the machines, create another key and change the config file to use that key. What error message appears in the log when you use the wrong key? Where in the handshake does the authentication fail?  



