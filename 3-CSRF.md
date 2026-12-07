# Cross Site Request Forgery (CSRF)

A web security attack that tricks a logged-in user’s browser into making an unintended change on a website. Ways in which a malicious website can transmit such commands; specially-crafted image tags, hidden forms, and JavaScript fetch or XMLHttpRequests. It abuses the trust a website places in a user’s browser and active session.
Common defenses include CSRF tokens and appropriately configured SameSite cookies.

## Low Difficult

Send a legitimate request to change the password ,check the url and the new password is being reflected there.
copy it and generate a html page for sending it to the target.
<img width="1906" height="233" alt="Screenshot_2026-12-07-100311" src="https://github.com/user-attachments/assets/be61a657-b73f-405a-bca6-4439431d237f" />

Upon opening this html file it will look like this to the user.

<img width="1920" height="1027" alt="Screenshot_2026-12-07-100329" src="https://github.com/user-attachments/assets/20517bd5-da7e-464b-b8fe-4db2cb5b9a2b" />

and upon clicking it will change the password of that user.

## Medium Difficult
