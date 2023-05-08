# Workflow overview

**Note.** The information on this page may be outdated.

When a user wants to use a service of a Web3 protocol, the Web3 protocol requests Albus to verify that the user complies with the policy that this Web3 protocol has set for this service. The user is then redirected to the Albus application website, where they can prove compliance with the Web3 protocol's policy and obtain a Compliance Certificate that confirms this compliance.

If the user has already obtained a Compliance Certificate for this service from this Web3 protocol earlier, and the Certificate is valid, it means the user is eligible and can use the Web3 service. If the Certificate has expired or is missing and the user has a Verifiable Credential containing the data required to prove compliance, this data is used to automatically generate a ZK Proof. After this, the Certificate status changes to **issued**, and the user becomes eligible to use the Web3 service.

If the user doesn't have the required Verifiable Credential, the user undergoes KYC verification with a chosen Issuer. After the verification, the Issuer signs and passes the Verifiable Credential to the user who stores it on-chain as NFT in their wallet. If the Issuer cannot provide the Verifiable Credential in the required format, it passes user data to a dedicated Adapter via API. This Adapter runs on the Issuer node managed by a Trustee outside of Albus framework. The Adapter converts the user data to the required Verifiable Credential format and encrypts it with the user's public key.

# Workflow diagram

![Albus workflow diagram](https://github.com/mfactory-lab/albus/blob/main/docs/assets/albus-workflow.jpeg)

# Architecture diagram

![Albus architecture diagram](https://github.com/mfactory-lab/albus/blob/main/docs/assets/albus-architecture.jpeg)

# Legal request for access to retained user data

<img src="https://github.com/mfactory-lab/albus/blob/main/docs/assets/albus-legal-request-simple.jpeg" width="600">
