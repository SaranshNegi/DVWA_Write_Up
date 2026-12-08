# Insecure Captcha

Captcha is a type of online test which attempts to deter bot attacks and spam by determining whether a user is a human or not.
CAPTCHAs protect online accounts by presenting challenges that are easy for humans to solve but difficult for bots, such as identifying distorted text or clicking checkboxes, which helps block automated account creation, login attempts, and spam. 

## Low Difficulty

The page requires captcha to change the password,without solving it it doesn't allow the user to change the password.

<img width="958" height="454" alt="Screenshot_2026-12-08-165707" src="https://github.com/user-attachments/assets/19ebffd4-8c32-46a8-b2d5-300110b5c4b9" />

Try updating it with correct captcha and it redirects us through another screen before accepting it

<img width="958" height="189" alt="Screenshot_2026-12-08-170445" src="https://github.com/user-attachments/assets/9cad8438-76ab-410c-be29-68e0adf0ca07" />

we can exploit this.

intercept the request in burp suite.
now lets directly skip to step 2 by editing the request

<img width="1920" height="1036" alt="Screenshot_2026-12-08-170517" src="https://github.com/user-attachments/assets/573660b7-b4c2-4972-9e86-63b915328638" />

we were able to bypass the captcha verification by this.

<img width="849" height="151" alt="Screenshot_2026-12-08-170532" src="https://github.com/user-attachments/assets/318b5fb2-8c3c-48b0-83ce-74f5e8fb36e3" />

## Medium Difficulty

Check the source code, the developer has added  passed_captcha term to verify now.

<img width="937" height="979" alt="Screenshot_2026-12-08-171149" src="https://github.com/user-attachments/assets/d6604507-3cf3-4389-935f-b1af3617c4b1" />

We can simply bypass this by setting its value true before sending it to the server and skipping to step 2.

<img width="1920" height="1026" alt="Screenshot_2026-12-08-171207" src="https://github.com/user-attachments/assets/515d26d5-fd8c-46b9-9d3e-856084ddd95e" />

passed.

<img width="876" height="161" alt="Screenshot_2026-12-08-171321" src="https://github.com/user-attachments/assets/709a9df9-5731-4ab8-af19-c2805e55e375" />

## High Difficulty


New lines of code has been added to the test,which checks 2 new values.

<img width="955" height="1020" alt="Screenshot_2026-12-08-171817" src="https://github.com/user-attachments/assets/5d22c3d4-f176-49da-89d0-d16bea46e498" />

Using burp we can simply enter the desired values and bypass this

<img width="1920" height="1022" alt="Screenshot_2026-12-08-172231" src="https://github.com/user-attachments/assets/5df9d0e6-5cd3-4644-8a92-e492fe82d449" />

set desired useragent and recaptcha-response.

<img width="922" height="167" alt="Screenshot_2026-12-08-172240" src="https://github.com/user-attachments/assets/2303b35d-974b-4ed0-aaf2-a0cbfc8ea4f9" />

and the password was changed.


   
