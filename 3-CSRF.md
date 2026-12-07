# Cross Site Request Forgery (CSRF)

A web security attack that tricks a logged-in user’s browser into making an unintended change on a website. Ways in which a malicious website can transmit such commands; specially-crafted image tags, hidden forms, and JavaScript fetch or XMLHttpRequests. It abuses the trust a website places in a user’s browser and active session.
Common defenses include CSRF tokens and appropriately configured SameSite cookies.

## Low Difficulty

Send a legitimate request to change the password ,check the url and the new password is being reflected there.
copy it and generate a html page for sending it to the target.
<img width="1906" height="233" alt="Screenshot_2026-12-07-100311" src="https://github.com/user-attachments/assets/be61a657-b73f-405a-bca6-4439431d237f" />

Upon opening this html file it will look like this to the user.

<img width="1920" height="1027" alt="Screenshot_2026-12-07-100329" src="https://github.com/user-attachments/assets/20517bd5-da7e-464b-b8fe-4db2cb5b9a2b" />

and upon clicking it will change the password of that user.

## Medium Difficulty

In this level the security has been upgraded in the source code we can see that it is checking http referer.


<img width="876" height="115" alt="Screenshot_2026-12-07-123040" src="https://github.com/user-attachments/assets/c3f465cd-843a-4578-a6f3-61b85ce67aa1" />


but it is only checking that if the request is from localhost , this means even if the referer is from attacker in localhost it will accept it as valid.


<img width="1920" height="1016" alt="Screenshot_2026-12-07-124700" src="https://github.com/user-attachments/assets/dea6b676-d8cc-4028-b112-e3bb8323c848" />


thus change the password and intercept it and simply add a referer header with localhost on it and it will accept it


<img width="1920" height="1022" alt="Screenshot_2026-12-07-124852" src="https://github.com/user-attachments/assets/05fcb047-30fb-424b-bc48-b4f2503b885a" />

it is accepting from any other user in localhost 

<img width="1920" height="1022" alt="Screenshot_2026-12-07-124909" src="https://github.com/user-attachments/assets/102f593f-e006-48e1-8c31-7594b3e1da7e" />

## High Difficulty
