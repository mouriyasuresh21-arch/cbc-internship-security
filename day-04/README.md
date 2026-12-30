# Day 4: Passwords and hashing

**What I built:** I created a Python program to demonstrate password hashing and verification. It generates a hashed password value and checks whether entered passwords match the original password.

**What it printed:** The stored password value was 97 characters long. The same password generated different stored values. The correct password verification returned True, while the wrong password verification returned False. It also displayed the SHA-256 hash of the word "password" for comparison.

**What I learned:** I learned how password hashing works and how to verify passwords without storing them in plain text. I also learned that salts can make the same password produce different stored hash values. Plain SHA-256 hashing alone is not suitable for securely storing passwords because dedicated password-hashing methods are needed.

![output](output_day4.png)
