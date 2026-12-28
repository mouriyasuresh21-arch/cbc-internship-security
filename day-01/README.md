# Day 1: Linux, users and permissions

What I built: I created a Bash script that generates two files and sets their Linux permissions using chmod.

What it printed: secret.txt had permission 600 (-rw-------), and shared.txt had permission 644 (-rw-r--r--).

What I learned: Linux permissions control who can read, write and execute files. Permission 600 keeps access private to the owner, 644 allows everyone to read, and 777 gives everyone full permissions, which is dangerous on shared systems.

![output](output_day1.png)
