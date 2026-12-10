# DOM Based Cross Site Scripting (XSS)
Dom refers to Document Object Model
in this type of attack,the payload is executed as a result of modifying the dom environment.Code runs in unexpected manner in client side code

## Low Difficulty

Lets select language , we can see that the language selected is being shown in the url.

<img width="933" height="43" alt="Screenshot_2026-12-10-104810" src="https://github.com/user-attachments/assets/954d641e-ab35-4a3a-9b1d-d58072824c05" />

lets input a payload there
<script>alert('DOM XSS')</script>

<img width="933" height="243" alt="Screenshot_2026-12-10-104958" src="https://github.com/user-attachments/assets/6e79929a-1dcd-48ad-8e3c-45fbbb7f1b6c" />

the msg is being reflected.

## Medium Difficulty

Security has been updated, in source code we can see that it is filtering "<script".

<img width="935" height="443" alt="Screenshot_2026-12-10-105343" src="https://github.com/user-attachments/assets/fbc76a76-33eb-456a-8bee-698b7a931b0d" />

So lets use different payload,rightclick and go to page source search the language by CTRL+F.

<img width="1920" height="1021" alt="Screenshot_2026-12-10-105510" src="https://github.com/user-attachments/assets/1efc5aaa-b476-4dd6-95ee-db19579bdc61" />

we can see that <select> tag is used before <script> tag.

Lets use this Payload-- </select><body onload=alert('XSS')>

<img width="904" height="37" alt="Screenshot_2026-12-10-105809" src="https://github.com/user-attachments/assets/f917a726-a208-43e4-80ed-8295e372d9b3" />

it worked.

<img width="904" height="236" alt="Screenshot_2026-12-10-105818" src="https://github.com/user-attachments/assets/d269ef84-32d9-4230-8987-2b15f6cd9a5d" />

## High Difficulty

now it is only accepting the 4 language names.
so we will use # so the code after it won't be submitted to the php server and it will accept all.
#<script>alert('DOMXSSDONE')</script>

<img width="904" height="50" alt="Screenshot_2026-12-10-110433" src="https://github.com/user-attachments/assets/4f4dd1a7-b2cc-401c-a2ba-f52873c962b1" />

enter and then reload the page.

<img width="904" height="225" alt="Screenshot_2026-12-10-110443" src="https://github.com/user-attachments/assets/0a69af12-4399-4ea2-a14e-66f8b64451ab" />

it worked 











