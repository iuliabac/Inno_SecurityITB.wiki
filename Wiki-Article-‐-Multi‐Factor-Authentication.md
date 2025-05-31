# Multi-Factor Authentication

With the rise of cyber threats, relying on passwords alone is no longer enough. Multi-factor authentication adds an extra layer of security by requiring a second form of verification, such as a code from an authenticator app. 

Some examples of these include in googles authentification. In which a person ca choose to have an extra step/layer of their authentification. When enetering a password, they will go another step, maybe it might be a SMS message, or an E-mail message regarding a code that they need to add. Once the required text has been implemented, they have now accees to the full website.

![image](https://github.com/user-attachments/assets/bae81c5b-abaa-4427-b80d-50ccd5e9a300)


In this project, I implemented MFA in a Laravel app in which is a simple dahsboard viewer. Only authentified people can view the simple dashboard and people without an account cannot view it. So that the user can acces their website in a safe way and to not 

## Why MFA?
Passwords can be stolen, guessed, or reused. MFA significantly reduces the risk of unauthorized access because an attacker also needs access to the second factor.

Login alerts help users detect suspicious activity early, adding another layer of protection.

How It Works
Users register and set up MFA using an authenticator app (Google Authenticator or similar).

On login, after entering their password, they must enter a time-based one-time password (TOTP).

After successful login, the app sends an email notifying the user of the login, including details like IP address and device info.

Rate limiting restricts login attempts to prevent brute force attacks.