# Security

## Secure connexion

```mermaid
sequenceDiagram
    participant C as Client
    participant S as ServerAPI
    Note over C,S: Establish secure connexion
    C->>C: Generate public and private key + UserId
    C->>+S: UserId + public async key
    S->>S: Generate Sync key
    S->>S: Encrypt Sync key with Async key
    S->>-C: Encrypted Sync key
    C->>C: Decrypt Sync key and store
    Note over C,S: Sending key signatures
    C->>C: Generate Public/Private "SignkeyClient"
    C->>S: UserId + Public "SignkeyClient"
    S->>S: Store Public "SignkeyClient"
    S->>S: Generate Public/Private "SignkeyServer"
    S->>C: Public "SignkeyServer"
    Note over C,S: Authentification
    C->>C: Give Credentials
    C->>C: Encrypt and Sign Credentials
    C->>S: UserId + Credentials
    S->>S: Check Signature, Decrypt and Check Credentials
    S->>S: Generate Token + Encrypt and Sign message
    S->>C: Token
    C->>C: Check Signature, Decrypt and Save Token
```