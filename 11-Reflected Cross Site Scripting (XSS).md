# Reflected Cross Site Scripting (XSS)

It is Present Where the input is being reflected on screen.
Impact Includes Data theft,account hijacking.

## Low Difficulty

In this level there's no xss security
lets try to enter a script
<script>alert('XSSS')</script>

<img width="878" height="212" alt="Screenshot_2026-12-10-181027" src="https://github.com/user-attachments/assets/c26fe9c6-a288-4b81-b53f-1fb3e65fbc7c" />

Lets Enter

<img width="585" height="191" alt="Screenshot_2026-12-10-181037" src="https://github.com/user-attachments/assets/3365224e-9ffb-499f-95f5-1e43001954bc" />

It Worked.

## Medium Difficulty

The security has been updated and it is not showing us pop up now
just plain text on screen.

<img width="1019" height="282" alt="Screenshot_2026-12-10-181451" src="https://github.com/user-attachments/assets/c7447093-e67e-4f88-9d62-966d5993396b" />

Check source code it is replacing <script> tag with '' blank space.

<img width="939" height="499" alt="Screenshot_2026-12-10-181632" src="https://github.com/user-attachments/assets/fd14efa6-da60-4f80-b3c5-b2c5970e6e86" />

Lets change the case of script to uppercase

<img width="884" height="268" alt="Screenshot_2026-12-10-181747" src="https://github.com/user-attachments/assets/6a43655b-58c4-46b7-93a9-46c3a0fcb49e" />

Worked.

## High Difficulty

In this level a regular expression is preventing execution of script tag in javascript.
then lets use another payload without script tag.
<body onload=alert('bodyxss')>

<img width="884" height="268" alt="Screenshot_2026-12-10-182225" src="https://github.com/user-attachments/assets/028beeaa-7d19-4b0a-80c3-5bff6cedbeb9" />

Worked this way.











