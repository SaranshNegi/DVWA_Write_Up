# Content Security Policy (CSP) Bypass

Content Security Policy (CSP) is used to define where scripts and other resources can be loaded or executed from. This module will walk you through ways to bypass the policy based on common mistakes made by developers.

## Low Difficulty

Check source code,it is only taking urls from certain domains.

<img width="1781" height="719" alt="Screenshot_2026-12-11-092414" src="https://github.com/user-attachments/assets/7739fc63-db65-4afa-9c93-b532770c3f58" />

lets create one from pastebin and create a new paste.select raw and copy the link and it will be executed as pastebin links are allowed.

<img width="1437" height="141" alt="Screenshot_2026-12-11-092740" src="https://github.com/user-attachments/assets/495d44dc-422c-4d93-9f78-bf48681b99bd" />

Paste it

<img width="957" height="357" alt="Screenshot_2026-12-11-092804" src="https://github.com/user-attachments/assets/c69d8f86-0ac0-4ca8-af81-8a36c4a4ccd1" />

it worked

## Medium Difficulty

This level requires a particular nonce value to accept input,as mentioned in the source code.

<img width="1739" height="628" alt="Screenshot_2026-12-11-093235" src="https://github.com/user-attachments/assets/e9b04de7-8742-402c-b642-8e42e0a35314" />

lets make a payload with script tag including the nonce value.
<script nonce="TmV2ZXIgZ29pbmcgdG8gZ2l2ZSB5b3UgdXA=">alert(1)</script>

<img width="920" height="204" alt="Screenshot_2026-12-11-093436" src="https://github.com/user-attachments/assets/e4932d02-30ae-4509-bb98-a553591af61d" />

<img width="597" height="206" alt="Screenshot_2026-12-11-093441" src="https://github.com/user-attachments/assets/07f4bc15-511e-479f-a915-addb9d597848" />

Worked.

## High Difficulty

On clicking the button a form is being generated and it is going to callback function with solvesum function.  

<img width="946" height="978" alt="Screenshot_2026-12-11-094000" src="https://github.com/user-attachments/assets/87ede4b5-086a-43a1-8801-2e00c56b31a2" />

lets attack that function by injecting payload through burp suite.

<img width="1902" height="1026" alt="Screenshot_2026-12-11-094200" src="https://github.com/user-attachments/assets/c3e90f35-e915-4630-b5c5-0a17079e0982" />

Changing the value with payload.

<img width="1902" height="1026" alt="Screenshot_2026-12-11-094223" src="https://github.com/user-attachments/assets/45b570ed-ba19-43f0-b26c-5e345fdd8d0f" />

<img width="605" height="234" alt="Screenshot_2026-12-11-094315" src="https://github.com/user-attachments/assets/7d8321c4-5997-4fc8-bbdd-02bd290faa8b" />

Worked.




