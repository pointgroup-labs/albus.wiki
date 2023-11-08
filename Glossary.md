# For users

## Entities and modules

**User (end user):** an individual or an entity that wants to transact with a Web3 protocol and uses Albus to prove compliance with its policy in a privacy-preserving manner through Zero-Knowledge Proofs (ZKP). users pass verification with an Issuer and obtain digital credentials from it. These credentials are stored in a user's wallet and are controlled by the user. In the SSI model, a user plays the role of a Holder.

**Web3 protocol (business user)**: a blockchain-based business that uses Albus to verify that users who want to use its service comply with the policy that the business set for this service. Albus provides a tool for Web3 protocols to conduct this verification without accessing user data, and to make the portion of user data required under applicable data retention regulations accessible to authorised entities with legitimate request. In the SSI model, a Web3 protocol plays the role of a Verifier.

**Issuer:** a trusted entity that verifies users and issues digital credentials for them. If an Issuer cannot issue a credential in the required format, it provides user data in its own format to a dedicated Adapter via API. One of the common types is a KYC (Know-Your-Customer) provider, which specifically deals with KYC verification.

**Trustee**: A Trustee is a trusted compliance partner that holds a share of the key required to decrypt retained user data in case it is required by an authorised party with legitimate request, for example a government agency or an audit firm. A Trustee can be an organization with a focus on compliance or regulatory affairs.

## General terms

**Compliance Certificate**: a Compliance Certificate is issued for a user for a certain period of time as proof that the user complies with a Web3 protocol's policy.

**Digital credential**: a digital document in the W3C Verifiable Credential format that contains user data. Digital credentials are issued for users by Issuers or the Issuer node, and are used to prove user compliance with a Web3 protocol's policy through Zero-Knowledge Proofs. Digital credentials are controlled by users and can be revoked by their Issuers upon request, for example when a credential expires or a user's status changes.

**Policy**: a requirement or a set of requirements defined by a Web3 protocol for its specific service using Albus. These requirements are based on internal rules and/or external regulations. Their combination may broadly vary: age + jurisdiction, age + banking account, age + jurisdiction + banking account, etc. In order to provide AML-compliant services to users on public chains, Web3 protocols must verify that the users who want to use their services comply with the requirement(s) set for these services.

**Retained user data**: user data that must be retained by Web3 protocols under applicable data retention regulations. This dataset includes essential user data required to generate a Zero-Knowledge Proof and additional user data specified by a Web3 protocol as the information that may be requested by authorised entities with legitimate request (e.g., a government agency or an audit firm).

Users cannot delete their retained user data, but they can view it and request its deletion. In the latter case, the retained user data will be set for deletion and deleted after a regulatory retention period expires.

# For developers

**Adapter**: a dedicated service that runs on the Issuer node. It fetches user data from an Issuer via API and converts it to the W3C Verifiable Credential format. Each adapter is dedicated to a specific Issuer.

**Circuit**: a cryptographic circuit built with circom for generating Zero-Knowledge Proofs. It takes two types of input: a private and a public one. In the context of Albus, a circuit takes a user's private data, for example a birthdate, as private input, and a Web3 protocol's policy as public input. For example, if a Web3 protocol needs its users to be over 18 years old, an age circuit will be used that will take a user' birthdate as private input and the Web3 protocol's age requirement as public input.

**Issuer node:** a node operated by a Trustee outside the Albus framework. It runs adapters dedicated to specific Issuers and issues digital credentials for users if an Issuer cannot issue a credential in the W3C Verifiable Credential format.

**Public input**: a publicly known policy set by a Web3 protocol for its service and used as input to a cryptographic circuit to generate and/or verify a Zero-Knowledge Proof.

**Private input**: user data from a digital credential used as input to a cryptographic circuit to generate a Zero-Knowledge Proof.

**Proof request**: a blockchain accound created when an end user submits a request for a ZK Proof. Proof requests contain retained user data and encrypted key shares of Trustees. On the frontend, it is represented by a Compliance Certificate that an end user receives once they prove compliance with a policy through a ZK Proof.

**Secret sharing scheme:** retained user data is encrypted using a secret sharing scheme, which involves splitting the key required to decrypt this data into multiple shares and passing each share to a Trustee. After the split, the key can be reconstructed using a specific number of these shares, for example two out of three. This cryptographic scheme ensures that retained user data cannot be accessed arbitrarily by any single party, but are always accessible to users for viewing and can be made accessible to authorised parties with legitimate request if necessary. Each key share is encrypted with a public key of the Trustee it belongs to, and stored in a proof request.

**Zero-Knowledge Proof (ZK Proof)**: a Groth16 zk-SNARK (Zero-Knowledge Succinct Non-Interactive Arguments of Knowledge) proof generated by a circuit based on public and private input. This proof enables one party to prove to another that a statement is true without revealing any information beyond the validity of the statement itself. This type of ZK Proof is small in size and quick to verify, and non-interactive, requiring no back-and-forth communication between the prover and verifier. Groth16 is particularly notable for its efficiency and is widely used in blockchain applications, such as in Zcash, to ensure privacy and scalability by enabling the verification of transactions without disclosing the transactions' details.
