# Brute Force

Brute force is a type of attack where we use trial and error to enter various values that can possibly fit into the fields and give us the required output.
For example, if we try to input various types of usernames and password into a login form, then,we can try it until we get the actual username, and the password.
This can be automated by various Brute Forcing tools or by manually entering different values in the input fields.

## Low Difficulty

In the first challenge, We will first load the DVWA website, then We will input Then we'll input the username and password for the login page and we will try to see the output. 
First it will show that it is a Invalid username and password 

We will try this again by using burp suit which will then we will intercept the data, and we will will forward it to the in. in will forward it to the intruder and the intruder will and in the intruder we will will select the password phase. and will perform a smiper attack,while setting the username as the "admin" by default.


<img width="1912" height="1027" alt="Screenshot_2026-12-04-110419" src="https://github.com/user-attachments/assets/0d91db1e-d564-40ca-af6b-691c87d863ec" />



We will select the password column. then and then we will set the payload. payload for that in the password payload we can various different payloads which are very common and for the login passwords. such as 12345, admin, admin123, or password then we will select .... etc .



<img width="1920" height="1031" alt="Screenshot_2026-12-04-110948" src="https://github.com/user-attachments/assets/1b0cee11-9ac7-40dd-a044-4e91dab318a6" />



Then we will start the attack. After the brute-forcing attack, we will see the result of them,we can see that the with the username "admin" and the password "password" we have gained access to admin portal which we can check through to the render field. And this way we have cleared the first stage of the brute force attack with the low Difficulty


<img width="1900" height="1031" alt="Screenshot_2026-12-04-114852" src="https://github.com/user-attachments/assets/64a84021-5010-46d5-875c-d323b7faecdf" />

