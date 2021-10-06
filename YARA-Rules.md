# What are YARA Rules?

> Rules you write and use to find malware in your system, similar to search field for pieces of malware code

1. YARA stands for Yet Another Recursive Acroynmn or Yet Another Ridiculous Acronym 
2. Attackers may reuse code in different malware campaigns
3. YARA rules are created to search for those pieces of code
4. YARA rules can include:
    * Keywords rule followed by a rule identifier 
    * A set of keywords are reserved and cannot be used as identifiers
    * Same lexical conventions of the C programming language
    * Any alphanumeric character and the underscore character but first character cannot be a digit
    * Rules generally composed of two sections:
        * Strings - can be omiited if the rule doesn't rely on any string
        * Condition - always required
    * Text strings can be defined in text or hexadecimal form
    * Condition section is where the rule resides and must contain a boolean expression to determine a file or processes satisfies the rule or not
    * Can include comments section
    * MANY string and condition types see https://yara.readthedocs.io/en/latest/gettingstarted.html for more information

5. Rules are only as good as the information they are based on
    * If attackers change a piece of the their code 
    * A new YARA Rule will be needed

6. YARA Rules are created by experts after cyber events and shared publicly to help defenders identify potential malware in their systems

Source: https://archerint.com/what-are-yara-rules/