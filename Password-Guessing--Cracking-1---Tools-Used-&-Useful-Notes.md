Written in order of use in password Guessing

## Cewl

Cewl is capable of taking text off of website(s) and formulating it into a potential password list

Example command structure:
cewl -d <number> -m <number> -w <output file to write to> <url>

Flag Breakdown:

-d: specifies number of pages starting from the parent that can be traversed

-m: minimum length for acquired words 

-w: output file 

## RSMangler

RSMangler modifies a wordlist to make it more password-like

Example command structure:
sudo rsmangler --file <wordlist you generated> --output <output file> -x 12 -m 9 -l -s -e -i -p -u -a

**run as sudo**

Flag Breakdown:
--file|-f: Wordlist

--output|-o: output file

-m: minimum password length in characters

-x: maximum password length in characters

-l: make the provided word lowercase

-s: Swap the case of the provided word

-e: add "-ed" to the end of the provided word

-i: add "-ing" to end of provided word

-p: permutate the words

-u: make the word uppercase

-a: create an acronym from entered words


## Hydra

Hydra is a network logon cracking tool that can work on many different services.

Example command structure:
sudo hydra -l <username> -P <password file> <IP> -t 4 <protocol (ssh)>

-l: login file/name 

-p: password file/name 

-t: number of tasks of connections