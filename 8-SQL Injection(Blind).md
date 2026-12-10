# SQL Injection(Blind)

Blind SQL injection is identical to normal SQL Injection except that when an attacker attempts to exploit an application, rather then getting a useful error message, they get a generic page specified by the developer instead.

 ## Low Difficulty

 Here the server is replying in true or false type of value.
 we can use sleep() and then determine the results,to determine if it is vulnerable we will enter--
 ' or sleep(5)#
 <img width="874" height="215" alt="Screenshot_2026-12-09-104821" src="https://github.com/user-attachments/assets/37818238-476d-428f-b24f-94cf6145fd20" />

we can see it is taking unusually longer time to respond this tells us that query is being executed and it is vulnerable.Then we can use sqlmap tool to fetch data about the DBMS.

 ## Medium Difficulty
Use SQLMAP tool to extract data for this level





