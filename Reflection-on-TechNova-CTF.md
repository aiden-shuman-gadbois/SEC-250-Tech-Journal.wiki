1. Describe the complete attack path you took from initial reconnaissance to gaining SSH access. What were the critical steps?  
     
Finding what version of Apache the system ran on - finding Apache vulnerability - decrypting password - finding the correct username.  

2. If you were TechNova's security team, at which stage do you think you could have detected this attack? How?  
  
You could have detected the multiple login attempts over a short time frame when the attackers were trying multiple usernames.  

3. Rate the severity of the Apache 2.4.49 vulnerability on a scale of 1-10. Justify your rating using CVSS score and business context  
  
I would rate it as an 8. The reason I say this is because of the path traversal exploitation available in this mode. Along with the fact that it could potentially be turned into a full web takeover.  
  
4. After reading the risk acceptance form, explain WHY TechNova chose to keep the vulnerable server running instead of patching immediately  
  
MegaCorp pays a large amount of money for legacy services. They had a contract that guaranteed support for their legacy environment.  
  
5. Do you agree or disagree with TechNova's decision? Support your answer with specific reasoning about business vs. security trade-offs  
  
I disagree with TechNova's decision to accept a contract that requires them to run servers that have such extreme vulnerabilities. They are putting their servers at risk, along with a potential lawsuit.  

6. What compensating controls (safety measures) did TechNova put in place to reduce risk while keeping the vulnerable server running?  
  
They kept the server isolated in a test subnet

7. Are these compensating controls adequate? What additional controls would you recommend?  
  
I would recommend hiding which version of Apache the web server is running on to make the vulnerabilities less obvious.  

8. Is it ethical for a company to knowingly run vulnerable systems?  
  
It depends on the circumstances. If the company actively consents to running a vulnerable server and is contained, then it could be ethical. But if they are running a vulnerable server that holds people's private information, then no.    

9. Under what circumstances is this acceptable vs. negligent?  
  
Explained above  

10. If TechNova were breached by a real attacker, should the leadership team face legal consequences? Why or why not.  
  
They should not because they are required to use web servers that must be compatible with legacy software, as due in their contract.  