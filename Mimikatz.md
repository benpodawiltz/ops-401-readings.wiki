# What is Mimikatz?
> Mimikatz originally created by Benjamin Deply to show Microsoft that their authentication protocols were vulnerable to attack
1. Open-source application allows users to view and save authenticted credentials like Kerberos tickets
2. Kept up-to-date by developer
3. Attackers use mimikatz for credential harvesting and escalating privileges 
4. Pentesters use mimikatz to detect and exploit vulnerabilities in networks to be fixed

## What can Mimikatz do?
1. Pass-the-hash
    * Windows USED to stored password data in an NTLM hash
    * Mimikatz used to pass the hash string to the target computer to login
    * No password cracking just the hash
    * One key to rule them all
2. Pass-the-ticket
    * Windows NOW stores password data in tickets
    * Mimikatz used to pass a kerberos ticket to another computer and login with it
3. Over-Pass the Hash (Pass the key)
    * Passes a unique key to impersonate user stolen from domain controller
4. Kerberos Golden Ticket
    * Pass-the-ticket attack but specific to KRBTGT or Kerberos Ticket Granting Ticket = the account that encrypts all the other tickets
    * A golden ticket gives you domain credentials to any computer on the network 
5. Kerberos Silver Ticket
    * Pass-the-ticket attack but uses feature on Windows that is easy to use services on the network
    * Kerberos grants the TGS ticket, and user can use the ticket to log into any services on network
6. Pass-the-Cache
    * Similar to pass-the-ticket but uses the saved and encrypted login data on Mac/UNIX/Linux system


## How Do you Use Mimikatz?
1. When run with executable = Mimikatz console in interactive mode to run commands in real time
2. Run as Admin
3. Check version
4. Extracting clear text passwords from memory
    * module sekurlsa - dump passwords from memory
        * mimikatz # privilege::debug
    * log functions
        * mimikatz # log nameoflog.log
    * output all of the clear text passwords stored on computer
        * mimikatz # sekurlsa::logonpasswords
5. Crypto Module
    * CryptoAPI - list and export certificates and their private keys
    * Kerberos - Kerberos API - extract and manipulate kerberos tickets
    * Coffee - for coffee ASCII
6. Lots of resources and tooling available for pentesters

Source: https://varonis.com/blog/what-is-mimikatz/

