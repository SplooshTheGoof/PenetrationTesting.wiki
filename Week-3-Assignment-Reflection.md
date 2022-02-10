## Assignment 3.1 - PowerShell and DNS
For this the most difficult part was iterating through the IP addresses in the range 1-254
- This was accomplished through the code -1..254 | ForEach-Object {-  Where the outputs of the values 1-254 are piped to a command where for each new value a command will be executed using it

Upon each iteration it combines the provided network address, (seen in line 1 of the code) and appends the host address (the value from 1-254) in the line - $network.$_ -