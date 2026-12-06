# Command Injection
Command injection is an attack where a vulnerable web app lets an attacker execute arbitrary operating system commands on the host through unsafe handling of user input. It happens when the application passes user-controlled data (like form fields, cookies, or HTTP headers) to a system shell without proper input validation.

## Low Difficulty
In this level we can see that we have to provide an IP address or a domain name in order to ping it and get the results So this means that when we are providing the IP address or the domain name to the website it is providing us the details by pinging it manually,by its own terminal. 
<img width="1920" height="1080" alt="Screenshot_2026-12-06-091853" src="https://github.com/user-attachments/assets/45fd2ac7-7e13-4a44-a6ac-1ffcc62fb67d" />

We can also verify this. If we open the source code, it is mentioned there that command is running that is being used to get the details of the provided IP address. 

<img width="943" height="418" alt="Screenshot_2026-12-06-091916" src="https://github.com/user-attachments/assets/281a2ff5-f0f0-47d1-bd90-4575cbb2c157" />

First, it is determining the type of OS. that can be windows or linux and then according to it It is pinging the target and providing us with the details 
So we can use this vulnerability in order to supply different types of command so that we can get different output

<img width="1230" height="841" alt="Screenshot_2026-12-06-092123" src="https://github.com/user-attachments/assets/e7384490-529c-478b-a1c7-f665db325e94" />

## Medium Difficulty

Now in the medium level, when we enter the same command by giving the domain name and another command,we can see that it is not giving us the output. it is because in the source code we can see that there is new line of code has been added which is substituting the "&&" due to which we aren't getting any output from that command. 

  <img width="244" height="109" alt="Screenshot_2026-12-06-092557" src="https://github.com/user-attachments/assets/c72d5337-1399-4f74-86a8-11e09293da33" />

  
  In order to tackle that, we can simply put single '&' or '|' between the two commands and send it. If we do this then we can bypass this blockage and get access to the system.

## High Difficulty

In this level the blocklist has been further updated to filter out more connectors.

<img width="266" height="259" alt="Screenshot_2026-12-06-093240" src="https://github.com/user-attachments/assets/2c3e1736-c2f6-4cf9-aa28-d2e642a0b492" />


Check the page source code correctly, you can see that vertical bar has a space after it. Now what will  happen if we don't put a space after the vertical bar and directly give the second command. 
Let us check. Yes, we are able to execute that command as the code only replace the single vertical bar with a space after it. 

If we don't enter the space and directly enter the second command, then we can bypass this blockage.
 <img width="785" height="299" alt="Screenshot_2026-12-06-093707" src="https://github.com/user-attachments/assets/e4a1f2de-8a57-4800-8eb4-0c06bc954050" />



