# [Code for this week][code] 


## Assignment 3.1 - PowerShell and DNS
For this the most difficult part was iterating through the IP addresses in the range 1-254
- This was accomplished through the code -1..254 | ForEach-Object {-  Where the outputs of the values 1-254 are piped to a command where for each new value a command will be executed using it

Upon each iteration it combines the provided network address, (seen in line 1 of the code) and appends the host address (the value from 1-254) in the line - $network.$_ -

## Assignment 3.2 - DNS Uses both UDP and TCP
For this there were a few steps that caused minor issues (mostly me being obtuse):
1. Wireshark capture rules
     - Wireshark capture rules are different form filter rules and need to be defined prior to selecting your interface
2. Setting nslookup to Utilize TCP
     - I tries -set vc, "set vc", -set=vc, and many others before trying just -vc 


## Class activity 
I had no real issues withe this as having a group to run through it with didn't create any issues that no one know the answer to

[code]: https://github.com/SplooshTheGoof/PenetrationTesting/tree/main/Week%203