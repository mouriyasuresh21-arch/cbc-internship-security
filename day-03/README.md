# Day 3: How the web talks: HTTP

**What I built:** I created a Python program using Flask's test client to inspect the HTTP response headers of the cybersecurity practice application and identify missing security headers.

**What it printed:** The application returned a status of 200 OK. It displayed the response headers Content-Type, Content-Length and Vary. It identified five missing security headers: Content-Security-Policy, X-Frame-Options, X-Content-Type-Options, Strict-Transport-Security and Referrer-Policy.

**What I learned:** I learned how HTTP requests and responses work, how to inspect response headers using Python, and how security headers help protect websites against common web security risks such as clickjacking, content injection and insecure connections.

![output](output_day3.png)
