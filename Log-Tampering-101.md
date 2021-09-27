# Ethical hacking: 101
> Logs are designed to record everything that occurs in a system, including hacking attempts

1. Ethical hacking - basics of log tampering
2. Skills - disabling auditing, clearing logs, modifying logs and erasing command history

**Imagine fresh snow around a cookie jar, a person who tries to steal a cookie will leave tracks, this is the purpose of logs**

## Disabling Auditing
1. If auditing is turned off, then there will be no logs for evidence
2. Auditpol = windows: disable auditing and see level of logging administration has set

## Clearing Logs
1. Clearlogs.exe
    * installed and run to clear the security logs = clearlogs.exe -sec
    * if .exe is left on machine will provide evidence of log tampering
    * event ID 1102(S) will be displayed as event on windows 10 or 2016 server

2. Meterpreter
    * meterpreter>clearev
    * developed by Metasploit and Matt Miller in 2004

3. Windows Event Viewer
    * Clear logs in event viewer because disabling auditing will itself show up as an event

4. Linux systems
    * Shred -vfzu auth.log
    * shred and erase the lof file on the target system

## Modifying Logs
1. Knowing where your logs are located is crucial
2. May need a text editor to modify logs

## Deleting Commands
1. Bash records commands stored at ~/.bash_history if you want to clear them
2. Where does windows store saved CLI tooling? 
    * commands are saved only for current working session only but to access them after a sessioncmd
    * doskey /h>c:\cmd_histroy.txt
    * create a .txt file to capture previous cmd in CMD

_Log tampering detection maybe one of the first action a hacker may take during a breach_

Source: https://resources.infosecinstitute.com/topic/ethical-hacking-log-tampering-101/