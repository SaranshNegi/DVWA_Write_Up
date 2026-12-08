# File Upload

## Low Difficulty

upload a file

<img width="887" height="389" alt="Screenshot_2026-12-08-075656" src="https://github.com/user-attachments/assets/9cf1eae8-9349-4bea-85f1-01591454d371" />


we can see that all extension of files are being accepted and it is also showing us the path where the file is being executed.
lets upload a php file to execute commands on the server.

<img width="1920" height="185" alt="Screenshot_2026-12-08-080152" src="https://github.com/user-attachments/assets/654ed880-2278-46b4-ad2e-d6ae87ccd4c0" />

now lets upload this php file.

<img width="891" height="270" alt="Screenshot_2026-12-08-080244" src="https://github.com/user-attachments/assets/32893903-5f23-45c3-9261-f00dcd53ef62" />

now we can run commands on the server via uploaded file

<img width="894" height="47" alt="Screenshot_2026-12-08-080415" src="https://github.com/user-attachments/assets/e94aac82-f7e0-4c79-ad0a-14d5456c3b1a" />

<img width="498" height="68" alt="Screenshot_2026-12-08-080425" src="https://github.com/user-attachments/assets/c244b474-8543-4d64-aadc-0d0aab559421" />

## Medium Difficulty

In this level it is not accepting files which are not in jpeg or png format.

<img width="872" height="217" alt="Screenshot_2026-12-08-080810" src="https://github.com/user-attachments/assets/0f08f1e6-bf8e-472a-907f-30ded4b23f38" />

so we will use burp suite to edit the request we send
send it to repeater And change file name to jpeg and content type to- image/jpeg

<img width="1920" height="1021" alt="Screenshot_2026-12-08-081724" src="https://github.com/user-attachments/assets/91599cfa-b02a-475e-a452-ace68570661d" />

 and we can see the file has successfully uploaded

 <img width="981" height="812" alt="Screenshot_2026-12-08-081759" src="https://github.com/user-attachments/assets/2c122e55-a011-45cb-904c-485f027507fb" />


## High Difficulty

This time The server is not only checking the file extension and type it is also checking file content. 
use exiftool and upload a php command in comment of an image

<img width="1887" height="222" alt="Screenshot_2026-12-08-084402" src="https://github.com/user-attachments/assets/2fdf3362-b847-4dd0-84de-6cf17f3af37f" />

the image has been uploaded and it can be exploited by command injection and changing the file extension to php.

<img width="958" height="301" alt="Screenshot_2026-12-08-084509" src="https://github.com/user-attachments/assets/5f666f3e-bc9e-43cf-b9cf-94b9914960cb" />



