# What is PKI ( Public Key Infrastructure)?
> "Public Key Infrastructure (PKI) is a technology for authenticating users and devices in the digital world. The basic idea is to have one or more trusted parties digitally sign documents certifying that a particular cryptographic key belongs to a particular user or device. The key can then be used as an identity for the user in digital networks."

1. Users and devices that have keys are called entities
2. Anything can be associated with a key that it can use as identity
3. Programs, process, manufacturer, component, or other items
4. Purpose of a PKI is to securely associae a key with an entity

**A trusted party signing the document associating the key with the device is called certificate authority (CA)**

5. The CA also has crytographic key it uses for signing certificates
6. Most computers and web browsers trust a hundred or so CA by default
7. PKI relies on digital signature technology, which uses public key encryption
8. A secret key, or Private key,  of each entity is only known by that entity and is used for signing
9. Public key which is used for verifying signatures cannot be used for signing.
10. Public key made available to anyone - included with certificate document

## X.509 Standard
1. PKI uses a standardized machine-readable certificate format called X.509v3
2. Used to be ISO standard now a RFC 3280

## Common Uses of Certificates
1. Secure Web Sites - HTTPS
    * SSL certificates - Secure Socket Layer protocol used with HTTPS now using the newer version TLS (transport layer securtiy)
    * HTTPS - certificates server to indentify the website you are connecting to, to secure the connection such as prevent stolen credit card numbers
    * Certificates and cryptographic authentication - prevent MitM attacks. For secure communications to authenticate communicating parties and encrypt the communications to protect passwords and data

2. Authenticating Users and Computers - SSH
    * Secure Shell protocol - supports certificates for authenticating hsots and users
        * OpenSSH uses proprietary format while Tectica SSH uses standards-based X.509 certificates

3. Email Signing and Encryption
    * S/MIME standard specifies a message format for signed and encrypted messaging
    * PGP (Pretty Good Privacy) and its free version (GPG) GNU Privacy Guard use their own certificate format = different trust model
        * Both offer email encryption

## Security Limitations of PKI
1. Main weakness of public PKI is any certificate authority can sign a certificate for any person or computer
2. CA exist in many different forms of global government and can create or be coerced to create parties they should not vouch for
3. Intelligence agencies can use fraudulent certificates for espionage, malware injection, forging messages or dirupt/discredit adversaries
4. ONlY limited trusted should be place on certificates from public CA
5. Some organizations run thier own certificate agencies internally

## SSH Role in the Development of Public Key Infrastructure
1. Early pioneer in PKI
2. Proposed an alternative approach to SPKI (simplePKI)
3. Selling advanced CA product called SSH Certifier from 2001 onwards
4. Pioneered support for multiple certifcate authoriites and registration authorities

Source: https://www.ssh.com/academy/pki#authenticating-users-and-computers---ssh


PKI _ video: https://www.youtube.com/watch?v=3yuad7_bszE

The key management lifecycle
1. Key generation
    - create  a key with the requested strength using proper cipher
2. Certificate Generation
    - Allocate a key to a user
3. Distribution
    - Make the key available to the user
4. Storage
    -Securely store and protect against unauthorized use
5. Revocation
    -Manage keys that have been compromised
6. Expiration
    -may have an "expiration"

Digtial Certificate
1. A public key certificate
    _ binds a public key with a digital signature
    _and other details about the keyholder
2. A digital signature adds trust
    _PKI uses Certificate Authority for additional trust
    _Web of trust adds other users for additional trust
3. Certificate creation can be built into the OS
    _Part of Windows Domain services
    _3rd party Linux options

**Can add certificate extentions**

Commercial certificate authorities
1. Built into any browser
2. Purchase your web site certificate
3. Create a key pair, send the public key
4. May provide different levels of trust

PKI Trust Relationships
1. Single CA
2. Hierarchical 
    * single CA to intermediate CA
    *distributes the certification load
Key Revocation
1. Certificate Revocation List (CRL)

Revocation details to the browser
1. OSCP (online certificate status protocol)
2. Not all browsers/apps support OSCP