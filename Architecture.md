# Albus architecture

![Architecture diagram](https://github.com/mfactory-lab/albus/blob/main/docs/assets/albus-architecture.jpeg)

## Internal components

Albus Protocol includes 3 layers: frontend, blockchain, and backend.

### Frontend layer

The frontend layer includes 4 accounts that provide their users with access to the following functionality:

- **End user account**:
  - obtain Verifiable Credentials (VC);
  - delete Verifiable Credentials (VC);
  - create ZK Proof Requests (Certificates);
  - delete ZK Proof Requests (Certificates);
- **Business user account**:
  - create policies;
  - delete policies;
  - view ZK Proof Requests (Certificates) of end users;
- **Trustee account**:
  - store key shares for retained user data;
  - provide key shares in response to disclosure requests from authorised entities;
- **Authorised entity account**:
  - submit a retained data disclosure request to Trustees;
  - obtain a decryption key for decrypting retained user data.

### Blockchain layer

The blockchain layer includes:

- **encrypted VC (NFT)**: W3C Verifiable Credentials stored in encrypted form as NFT and controlled by end users;
- **policy**: a requirement or a set of requirements defined by a business user;
- **circuit**: a cryptographic circuit compiled with circom;
- **ZK Proof request**: a request for a ZK Proof created by an end user. A ZK Proof is linked to retained user data and to a set of key shares to be used to reconstruct the decryption key for decrypting the retained user data;
- **disclosure request**: a request created by an authorised entity for Trustees.

>**Note**: For detailed definitions, please refer to the [Glossary](https://github.com/mfactory-lab/albus/wiki/Glossary).

### Backend layer

The backend layer includes the following methods:

- VC methods;
- ZK Proof methods;
- Proof request methods;
- Policy methods;
- Circuit methods.

>**Note**: For details, please refer to the [Integration](https://github.com/mfactory-lab/albus/wiki/Integration) and [CLI](https://github.com/mfactory-lab/albus/wiki/Albus-CLI) sections.

## External components

On the outside, Albus Protocol on Solana interacts with **Issuers**, the **Issuer node**, and a network of **Trustees**:

An **Issuer** is a trusted third-party entity that verifies end users and, in case of successful verification, passes user data to a dedicated Adapter. One of the common types is a KYC (Know-Your-Customer) provider, which specifically deals with KYC verification.

A **Trustee** is a trusted compliance partner that holds a share of the key required to decrypt retained user data in case it is required by an authorised party with legitimate request, for example a government agency or an audit firm. A Trustee can be an organization with a focus on compliance or regulatory affairs.

Retained user data is encrypted using a **secret sharing scheme**, which involves splitting the key required to decrypt this data into multiple shares and passing each share to a Trustee. After the split, the key can be reconstructed using a specific number of these shares, for example two out of three. This cryptographic scheme ensures that retained user data cannot be accessed arbitrarily by any single party, but are always accessible to users for viewing and can be made accessible to authorised parties with legitimate request if necessary. Each key share is encrypted with a public key of the Trustee it belongs to, and stored in a proof request.

The **Issuer node** is a Node.js node deployed outside the Albus framework. It runs Adapters dedicated to specific Issuers and issues digital credentials for users in the W3C Verifiable Credential format.

An **Adapter** is a dedicated service that runs on the Issuer node. It fetches user data from an Issuer and converts it to the W3C Verifiable Credential format. Each adapter is dedicated to a specific Issuer.
