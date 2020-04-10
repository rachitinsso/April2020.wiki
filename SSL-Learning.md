SSL : Secured Socket Layer
TLS : Transport Layer Security

Both are cryptographic protocol

Three SSL:
SSL 1.0
SSL 2.0
SSL 3.0

Four TLS:
TLS 1.0 - Not Recommended for use
TLS 1.1 - Not Recommended for use
TLS 1.2 - Actively Used 
TLS 1.3 - Recommended for use

RSA is not used in TLS. Asymmetric encryption is not used in TLS.

TLS : Symmetric encryption is used for data transfer.

Establishing TLS connection :

Step 1 : Negotiate Cipher Suite : Browser sends list of Cipher Suites. Server selects one of the cipher suite.

What is Cipher Suite ? It tells how symmetric keys should be generated. Which algorithm will be used for data encryption. Also, it has information about hash and protocol.

Step 2 : Server sends certificate or chain of certificates to the browser. Mostly, it does not sends root certificate  bcoz it assumes root certificate is already stored in certificate store.

Step 3 : Browser verifies certificate 1) Verify Signature 2) Check Validity Period 3) Optional - Verify certificate is revoked or not

Step 4 : Generate Symmetric key based on the cipher suite selection. Symmetric key is issued by browser and send encrypted key using public key of server to the server. Sometimes Diffie hellmon method is used to generate key and sent to the public encrypted channel.

Step 5 : That's how TLS session is setup.  and encypted data is sent using symmetric key.







