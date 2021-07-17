# Applying The CIA Triad To Your Enterprise File Transfer
> Confidentiality, Integrity, and Availability -  "It's been proven that, in order to establish a secure system, you need to achieve these three objectives"

### Confidentiality
1. Refers to the principle of restricting access to or knowledge of certain data to certain individuals
2. trade secrets, key personnel salaries, list of customers, products, sales, etc - PII
3. attorney-client priviledge
4. healthcare HIPPA
4. trading partners info

**Confidentiality always a risk on open internet**


### Integrity
1. Principle of preventing data from being tampered with
2. "Data integrity is particularly crucial in business transactions where unauthorized alterations to data (whether intentional or accidental) can lead to disputes, report misstatements, and (in the case of fraudulent alterations) financial losses. "

**Like confidentiality, can be compromised by man-in-the-middle attack**

### Availability
1. File transfers, data access problems, power disruptions, network disruptions, server failures, missing files, DDoS attacks, and natural disasters are all things that can deter availability
2. Accessibility to data

## Techinical Solutions for Achieving Confidentiality in enterprise file transfers
1. Encryption - most closely associated with confidentiality
2. Makes data unreadable until decrypted
3. Two groups: data-at-rest and data-in-transit
4. File transfer requires encryption for both at-rest and in-tranist
5. Data-in-transit - achieved through solutions like SSL, FTPS, HTTPS, WebDAVs
6. Threats to file transfer confidentiality exist both while the files are traversing the network and while thier stored in the server
7. Data-at-rest - achieved through OpenPGP or other disk level or file level encryption solutions
8. Before, During, and After a file transfer is called End-to-End encryption
9. Authentication - restrict access to confidential data to authorized individuals - MFA

## Integrity in Enterprise file transfers
1. You can use hash functions, digital signatures
2. Enable file transfer recipients to determin if the files they receive have been tampered with along the way

## Availability in enterprise file transfers
1. Best way to ensure file transfers service availability is to set up a high availability (HA) cluster
2. 2 ways to do this:
    1. setting up one or more failover servers 
        * active-passive high availability configuration
    2. Two or more servers as active serverss
        * active-active high availability configuration
        * distribute the workload and reduce the chance of a server from going down due to overload

## CIA Triad-in-One
1. Challenging to use all three elements in disparate order
2. Find a single solution that incorporates all three (or more)
    * JSCAPE MFT Server - managed file server
        * data-in-motion encryption - FTPS, SFTP, HTTPS, WebDAVs, AS2 over HTTPS, OFTP
        * Data-at-rest encryption - OpenPGP
        * 2-factor authentication
        * Data integrity - hash functions and digital signatures
        * Built in support for HA configurations
        * Data Loss prevention (DLP) automatically detects  presence of sensiteve data and take appropriate action

Source: https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet


# What Are MD5, SHA-1, and SHA-256 Hashes, and How Do I Check Them?
> MD5, SHA-1, or SHA-256 strings of text allow you  to verify files to download aren't corrupted or tampered with.

## How Hashes Work, and How They’re Used for Data Verification
1. Hashes are products of cryptographic algorithms
2. Often fixed length regardless the size of the input data
3. MD5, SHA-1, SHA-256 are different hash functions
4. Linux .iso, Windows .exe file and run through hash function
5. Software companies will offer an official list of the hashes on thier websites so user can verify the integrity of the download
6. Verify file hasn't been corrupted during the download process
7. Useful if you have a file from unofficial source and want to confirm its legitimacy
8. Compare hash function with download to the list on offical distro's website
9. Collisions have been found with MD5 and SHA-1 - safe file and malicious file - result in same MD5 or SHA-1 hash

## How to Compare Hash Functions on Any Operating System
1. Method for comparison:
    * Windows - Launch PowerShell > C:\path\to\file.iso 
    * Get-FileHash - By defautl Hash will be displayed
    >Get-FileHash C:\path\to\file.iso -Algorithm MD5
    >Get-FileHash C:\path\to\file.iso -Algorithm SHA1
    >Get-FileHash C:\path\to\file.iso -Algorithm SHA256
    >Get-FileHash C:\path\to\file.iso -Algorithm SHA384
    >Get-FileHash C:\path\to\file.iso -Algorithm SHA512
    >Get-FileHash C:\path\to\file.iso -Algorithm MACTripleDES
    >Get-FileHash C:\path\to\file.iso -Algorithm RIPEMD160

2. Compare the results to the results you expect to see. If its the same value the hasn't been corrupted. 

    * macOS
    * Finder > Applications > Utilities > Terminal
    > md5 /path/to/file
    > shasum /path/to/file
    > shasum -a 1 /path/to/file
    * To show SHA-256 hash of a file run:
    > shasum -a 256 /path/to/file

    * Linux 
    * Terminal and run following commands:
    > md5sum /path/to/file
    > sha1sum /path/to/file
    > sha256sum /path/to/file

## Some Hashes are Cryptographically Signed for Even More Security
1. One avenue of attack remains - modified hashes on a distro's website or a man-in-the-middle attack and modify the web page in transite (HTTP instead of HTTPS)
2. Cryptographically signed hashes to protecct against modified hashes
3. Verify the cryptographic hashes to ensure the hash file was actually signed  by the distro if you want to be absolutely sure the hash and file weren't tampered with. 

Source: https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/

