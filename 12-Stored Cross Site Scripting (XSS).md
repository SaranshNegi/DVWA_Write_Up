# Stored Cross Site Scripting (XSS)

Happens when an application saves unsafe input and then later displays it to other users without proper escaping. For example feedback forms or message forms.

## Low Difficulty

lets simply put our payload.
<script>alert('StoredXSS')</script>

<img width="882" height="262" alt="Screenshot_2026-12-10-183341" src="https://github.com/user-attachments/assets/0660078a-8683-4dd8-b53b-041178e56189" />

It is being reflected so this is vulnerable for stored XSS,as whenever we open or refresh the page the pop up is appearing.

<img width="612" height="207" alt="Screenshot_2026-12-10-183350" src="https://github.com/user-attachments/assets/30ee9f55-fd6b-4337-b1ed-1a90c5ff7f36" />

## Medium Difficulty

Now the message column is highly secured,but name colummn has low level of security it is just filtering out script tag and it already has length limit.

<img width="1605" height="622" alt="Screenshot_2026-12-10-183754" src="https://github.com/user-attachments/assets/af89f846-2c04-4fbc-ad2c-89bf308ee168" />

lets increase its length limit by developer tools(F12).

<img width="1605" height="988" alt="Screenshot_2026-12-10-183949" src="https://github.com/user-attachments/assets/955d9b43-0732-4945-8b9b-ebfcde44e52a" />

now lets enter a modified payload.
<scr<script>ipt>alert('It WOrked')</scr<script>ipt>

<img width="939" height="319" alt="Screenshot_2026-12-10-184220" src="https://github.com/user-attachments/assets/91d225d7-35b7-4213-b9f4-8cd0ed1dfea4" />

<img width="577" height="192" alt="Screenshot_2026-12-10-184226" src="https://github.com/user-attachments/assets/af784f75-483f-4f11-ac19-d56ff4fa276b" />

Worked.

## High Difficulty

The name column is not fully secured lets enter a body onload payload there,first increase the length limit of name column by F12.

<img width="1705" height="645" alt="Screenshot_2026-12-10-184450" src="https://github.com/user-attachments/assets/2d0bc9ac-6909-40c9-8035-89236f9993ad" />

Entering Payload

<body onload=alert('BOOM!!')>

<img width="860" height="303" alt="Screenshot_2026-12-10-184658" src="https://github.com/user-attachments/assets/061ecae1-f0ee-4751-97e9-13dde63223d1" />


<img width="638" height="456" alt="Screenshot_2026-12-10-184706" src="https://github.com/user-attachments/assets/e9e3cd9e-95df-4ee0-b489-99769d8dea9a" />

Worked
























