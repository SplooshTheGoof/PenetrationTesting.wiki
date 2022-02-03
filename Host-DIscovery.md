## Tools
- NMap



## Nmap
### Key options
- '-A' OS information
- '--traceroute' runs traceroute
- '-sV' Version info
- '-sC' Script scanning 
### Useful pre-made commands and what they do
ie.
''' Command '''
- This command does X, Y, and Z

'''nmap -sn 10.0.5.2-50 | grep “report for” | awk { print $5} | tee ~/Desktop/sweep3.txt'''
- This command scans the IP addresses 10.0.5.2-50, and returns all active addresses, these are output to the file sweep3.txt
 
