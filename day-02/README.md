# Day 2: Networks: IP, ports and services

What I built: I created a Python port scanning script using the socket module. It checks nine common TCP ports on 127.0.0.1 and starts a temporary local web server on port 8000 for testing.

What it printed: The script checked nine common ports on 127.0.0.1. It detected two open ports: 8000 (http-alt) and 8080 (http-proxy). Port 8000 was open because the script started a temporary web server there. Port 8080 was already accepting connections in the Colab environment. The service labels are based on the script's port mapping.

What I learned: I learned about IP addresses, ports and network services. I used Python's socket module to check TCP connections on localhost and identify open ports. I also learned that an open port does not automatically mean a security vulnerability.

![output](output_day2.png)
