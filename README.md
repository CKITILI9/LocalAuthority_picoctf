#LocalAuthority_picoctf
- This challenge highlights the importance of checking secure.js, and how client-side checks is a vulnerability by itself.
---



#Steps Taken
- Launched the picoctf game.
- The game took me to a login page.
- Opened developer tools with ctrl shift I.
- Navigated to the Network tab.
- Entered a random username and password, clicked sign in, and viewed the request on the network tab
- Right clicked the secure.js request, and opened it on the Sources tab.
- Inside sources, I saw the checkPassword function, hardcoded with the following credentials: if( username === 'admin' && password === 'strongPassword098765' )
- Used those credentials to log in, and it was successful.
- Found the flag after signing in. 
---




#What we can learn
- secure.js is used to check resources that are loaded in a website (HTTPS)
- It checks things like scripts, images, styles, etc.
- Therefore, If anything is loaded outside HTTPS (like HTTP), it encourages a security threat that can be manipulated by attackers.
- secure.js mitigates this by monitoring and blocking any non HTTPS resources.
- For this challenge, secure.js is supposed to act as a security check for credentials.
- Unfortunately, the client credentials have been hardcoded on the JS checkPassword( ) function.
- So by monitoring the login request using the network tab, and checking the source code, I was able to see the credentials directly in the source code.
- Verification checks should take place on the server-side, because client-side checks can be bypassed.
----



#Flag
- picoCTF{[REDACTED]}



---
