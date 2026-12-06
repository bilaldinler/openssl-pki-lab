# OpenSSL PKI Lab



A practice project to learn how a two-tier PKI (Public Key Infrastructure) works using OpenSSL on Windows.



## Structure

Root CA -> Intermediate CA -> Server Certificate (`app.bilalpkilab.local`)



## What I did

\- Created a self-signed Root CA (`root-ca.pem`)

\- Created an Intermediate CA and signed its CSR using the Root CA (`intermediate-ca.pem`)

\- Created a Server certificate with SAN (Subject Alternative Name) and `serverAuth`, signed by the Intermediate CA (`server.pem`)

\- Verified the certificate chain

\- Revoked the server certificate, generated a CRL (`intermediate-crl.pem`), and tested the revocation check




## Commands Used



### 1. Root CA

```

openssl genrsa -out root-ca.key 2048

openssl req -x509 -sha256 -days 3650 -key root-ca.key -config root-ca.conf -out root-ca.pem

```



### 2. Intermediate CA

```

openssl genrsa -out intermediate-ca.key 2048

openssl req -new -sha256 -key intermediate-ca.key -config intermediate-ca.conf -out intermediate-ca.csr

openssl x509 -req -in intermediate-ca.csr -CA root-ca.pem -CAkey root-ca.key -CAcreateserial -out intermediate-ca.pem -days 1825 -sha256 -extfile intermediate-ca.conf -extensions v3\_intermediate\_ca

```



### 3. Server Certificate

```

openssl genrsa -out server.key 2048

openssl req -new -sha256 -key server.key -config server.conf -out server.csr

openssl x509 -req -in server.csr -CA intermediate-ca.pem -CAkey intermediate-ca.key -CAcreateserial -out server.pem -days 365 -sha256 -extfile server.conf -extensions v3\_server

```



### 4. Chain Verification

```

openssl verify -CAfile root-ca.pem -untrusted intermediate-ca.pem server.pem

```

Output: `server.pem: OK`



### 5. Revocation \& CRL Check

```

openssl ca -config crl.conf -revoke server.pem

openssl ca -config crl.conf -gencrl -out intermediate-crl.pem

openssl verify -CAfile root-ca.pem -untrusted intermediate-ca.pem -CRLfile intermediate-crl.pem -crl\_check server.pem

```

Output: `error 23 at 0 depth lookup: certificate revoked`


## Notes
- Used a two-tier hierarchy so the Root CA only signs the Intermediate CA; in a real deployment this lets the Root key stay offline, while day-to-day issuance is done by the Intermediate CA.
- Set `basicConstraints` with `pathlen:0` on the Intermediate CA to prevent it from signing additional sub-CAs.
- Kept all private keys (`*.key`) out of the repository via `.gitignore`.
