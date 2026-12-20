<span style="color:rgb(247, 145, 29)">Most vulnerabilities in authentication mechanisms occur in one of two ways:</span>
- The authentication mechanisms are weak because they fail to adequately protect against brute-force attacks.
- Logic flaws or poor coding in the implementation allow the authentication mechanisms to be bypassed entirely by an attacker. This is sometimes called "broken authentication".

## <span style="color:rgb(255, 0, 0)">Password-Based Login</span>

<span style="color:rgb(232, 150, 150)">Username enumeration:</span>
- **Length/content diff**: valid vs invalid usernames can differ by a byte or word even if the error text looks the same — sort Intruder's `Length` column for the outlier
- **Status code diff**: valid username may return 200 where invalid returns 302 (or vice versa) — check the `Status` column too, length can match while status doesn't
- **Timing diff**: valid usernames respond slower (Response recieved column), and use LONG passwords
- **Error message:** it might say "Incorrect username" and change to "Incorrect password" if the username is right
    To view the error message or any msg in intruder results: 
    1) in intruder click settings on the right menu, 
    2) go to **Grep-Extract** and click **Add**
    3) Click **Fetch Response**
    4) Highlight what you want to show and click OK
    5) Look for a typo or a different error message when the attack is done

<span style="color:rgb(232, 150, 150)">Brute-force / rate-limit bypass:</span>
- `X-Forwarded-For: <ip>` header, rotate the value every request or few requests— many apps trust this for the "real" client IP, bypassing IP-based lockout
- If lockout only counts *consecutive* failures per account, keep resetting the counter (Pitchfork: <span style="color:rgb(152, 226, 185)">payload 1 = usernames</span> / <span style="color:rgb(152, 226, 185)">payload 2 = numbers list (for X-Forwarded-For)</span>
    ![[Pasted image 20261210031921.png]]

<span style="color:rgb(232, 150, 150)">Brute-force / rate-limit bypass by correct login to reset the limit:</span>
     ![[Pasted image 20261220232439.png]]


- Check if the param accepts an array/JSON list — some backends iterate server-side, letting you test many passwords in **one** request and dodge per-request limits entirely:
```
POST /login HTTP/2
Content-Type: application/json

{"username":"carlos","password":["123456","password1","qwerty","letmein"]}
```

<span style="color:rgb(255, 149, 0)">HTTP Basic Auth:</span>
- Header is `Authorization: Basic base64(username:password)`
- In Intruder: place the payload marker inside the header value, add a **Base64-encode** payload-processing rule so plaintext wordlists still work

----------------------------
## <span style="color:rgb(255, 0, 0)">Multi-Factor Authentication (2FA)</span>

<span style="color:rgb(232, 150, 150)">Flow/logic flaws:</span>
- After valid username+password, try browsing straight to the authenticated page — some servers never check server-side whether the 2FA step actually finished
- 2FA verify step sometimes trusts an editable `username` field instead of binding to the session — log in as yourself to reach the code screen, then swap `username=victim` on the verify request while keeping your own session cookie

<span style="color:rgb(232, 150, 150)">Brute-forcing the OTP:</span>
- 4-digit code = 10,000 combos, fully brute-forceable:
```
POST /login2 HTTP/2
...
mfa-code=§0000§
```
- If the server invalidates the session after X wrong codes, use a Session Handling Rule → macro to silently re-run the login step and fetch a fresh session whenever needed, so the attack keeps running unattended

----------------------------
## <span style="color:rgb(255, 0, 0)">Password Reset / Account Recovery</span>

<span style="color:rgb(232, 150, 150)">Broken token binding:</span>
- Reset endpoint takes `token` + `username`/`email`; if the server only checks the token *exists* and never checks it belongs to that username, request a reset for your own account to get a valid token, then resubmit it with `username=victim`

<span style="color:rgb(232, 150, 150)">Host header poisoning:</span>
- Reset email link is built from the request's `Host` (or `X-Forwarded-Host`, if that's what the middleware trusts instead). Trigger/intercept the victim's reset request and swap it to an attacker domain:
```
POST /forgot-password HTTP/1.1
Host: your-collaborator-domain.net
...
username=victim
```
- Victim clicks the emailed link → their browser hits your domain → token shows up in your server/Collaborator logs

<span style="color:rgb(255, 149, 0)">Token entropy check:</span>
- Always check length/randomness — sequential, timestamp-derived, or short tokens are guessable without needing any of the logic bugs above

----------------------------
## <span style="color:rgb(255, 0, 0)">Session Tokens & "Remember Me" Cookies</span>

<span style="color:rgb(232, 150, 150)">Reverse-engineering the cookie:</span>
- Base64-decode first — plaintext patterns like `username:hash` or `username:timestamp` are common
- Make a throwaway account with a known password, inspect your own cookie, and diff it against a second account to isolate exactly what's hashed/concatenated

<span style="color:rgb(232, 150, 150)">Cracking & forging:</span>
- If the hash is a bare unsalted MD5/SHA1 of the password, crack it offline (hashcat/John) with a common wordlist
- Once the format's known, forge `base64(victim_username:cracked_hash)` and present it directly — skips login and 2FA completely
- Often chained with stored XSS elsewhere to steal the real cookie (`document.cookie`) first, then crack it offline since it encodes the password instead of being an opaque session ID