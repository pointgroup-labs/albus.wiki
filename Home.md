# What is Albus Protocol?

Albus Protocol provides on-chain Zero-Knowledge-based verification infrastructure for Web3 businesses and their users. Building on **Self-Sovereign Identity (SSI)** model, Albus harnesses the power of **blockchain** and **Zero-Knowledge Proofs** to create a privacy-oriented environment where Web3 businesses can verify their users, and users can prove claims about themselves to Web3 businesses. Albus also adds an extra layer of compliance by ensuring that user data can be safely retained under data retention law and made available to authorised entities with legitimate requests.

## Problem

There is no effective way for Web3 businesses to verify their users on blockchain without compromising the privacy of user data. Without proper verification practices in place, Web3 businesses are unable to capitalize on a number of important benefits that could give them a competitive edge or unlock new revenue streams. Such verification practices could also be part of a broader AML compliance solution that would allow businesses to bring institutional capital on-chain and/or tap into security token trading.

## Solution

In short, Albus Protocol enables Web3 businesses to verify their users on-chain, while preserving user privacy and ensuring compliance with data retention laws. In more detail, Albus:

- relies on **Self-Sovereign Identity (SSI) model** to enable users to prove claims about themselves and to allow Web3 businesses to verify these claims in an environment where parties can trust each other and users are in control of their data.
- utilizes **Zero-Knowledge Proofs (ZKP)** to preserve the privacy of the claims during the verification.
- employs **Shamir's Secret Sharing (SSS)** scheme and engages a network of **Trustees**, trusted compliance partners, to securely retain user data under data retention law and ensure that authorised entities can access it upon providing a legitimate request.

## Example

### Web3 Protocol

ACME DeFi is a DeFi protocol that operates in a regulated market. It can lend crypto only to users over 18 years old. ACME DeFi integrates Albus to verify that the users who want to borrow crypto from it are over 18 old.

A business user from ACME DeFi connects a crypto wallet to Albus and sets an age policy using a corresponding cryptographic circuit. From now on, all users who initiate borrowing transactions with ACME DeFi are verified for compliance with the age policy via Albus.

### End user

Bob is a regular user who wants to borrow crypto from ACME DeFi. He visits its website, chooses the service, and gets redirected to Albus. Once he connects his wallet to Albus, he has to obtain a digital credential that will contain the required claim—his birthdate. He passes KYC verification with a trusted third-party KYC provider and obtains the credential from it. The digital document is then stored on-chain as NFT and controlled by Bob.

Now, Bob needs to prove his age to ACME DeFi without disclosing his birthdate. He proceeds to request a Compliance Certificate on the website, and his birthdate is passed to the age circuit chosen by ACME DeFi above. This initiates the generation of a Zero-Knowledge Proof, which cryptographically proves that Bob is over 18 without revealing the birthdate. Once it's done, Bob obtains the Compliance Certificate, which means that his age is confirmed through Zero-Knowledge Proof and ACME DeFi can conduct a regulation-compliant borrowing transaction with him.

### Data retention

In order to ensure compliance with applicable data retention laws, Albus retains a certain set of Bob's private data. The dataset includes Bob's birthdate used for the age verification, and additional regulatory data. ACME DeFi specifies the regulatory data it needs to be retained in addition to Bob's birthdate in order to comply with the data retention law of the jurisdiction where it operates.

Albus utilizes Shamir's Secret Sharing (SSS) scheme and engages a network of compliance partners called Trustees to ensure that only Bob or authorised entities with legitimate requests can access the retained user data.

The SSS scheme encrypts Bob's birthdate and additional regulatory data, generating a specific number of shares of the decryption key. Albus distributes the key shares to the corresponding number of Trustees. They are compliance partners of Albus that hold the key shares, verify the legitimacy of requests from authorised entities, and handle other compliance-related inquiries for Albus.

If a fiscal or any other authorised entity submits a request for access to Bob's retained data, the Trustees verify the request. If it's legitimate, they provide their key shares to the authorised entity. After that, it can combine a pre-defined threshold number of these key share, reconstruct the decryption key, and use it to access Bob's retained data.

### Data security

Bob's personal data remains private and accessible to Bob throughout the whole time he interacts with Albus:

- Bob controls his **digital credentials** and can delete them at any time.
- Bob's **retained data** is encrypted with the SSS scheme and can be accessed only by Bob or an authorised entity with a legitimate request.

## Benefits

Albus Protocol opens up a number of attractive business opportunities and potential improvements for Web3 companies:

- **Target users and personalize offering**: knowing user demographics means improved targeting and personalization.
- **Mitigate user-associated risks**: privacy-preserving identification of users can mitigate the risk of exploitation and hacker attacks for smart contracts.
- **Institutional capital and security token trading**: an AML compliance solution incorporating Albus's zkKYC capability could help in attracting liquidity from institutionals and TradFi, or serve as a point of entry into the rapidly growing market of security tokens, such as tokenised RWAs.
- **Future-proof business**: as AML regulations tighten, DeFi businesses are increasingly pressured into proactively making business compliant with KYC and KYT requirements.

## Use cases

Albus can be leveraged by any Web3 business that needs reliable verification, whether it’s a monetary project, such as a DeFi protocol, or a non-monetary one, for example a metaverse.

### Decentralized Finance (DeFi)

- **DeFi platforms seeking new liquidity**: Albus makes sure every user has passed KYC verification—an integral part of AML compliance required so that regulated traditional finance and institutional players can make their liquidity available on blockchain.
- **Security token traders**: Tokenisers of real-world and illiquid assets, or any other security token traders, must comply with KYC/AML regulations to be able to operate on public blockchains. Albus’s ZK-based KYC is an important part of these regulations.
- **Undercollateralized lending services**: These lending platforms can use Albus for scoring users and improving risk management performance, ultimately making their way to secondary loan markets.
- **Any DeFi platform that wants a future-proof business**: Soon, new regulations will start to apply in practice in the DeFi space. Any DeFi platform looking to operate in the new regulatory environment will have to put new compliance practices in place. Albus can facilitate that.

### Other industries

- **FinTechs requiring PoF verification**: FinTech and any other platforms that require Proof-of-Funds (PoF) verification can integrate Albus to make sure that their users have enough money to be eligible for a transaction or a service, without demanding access to sensitive data.
- **Logistics and transportation industry**: Albus provides these companies with a solution to identify suppliers (KYS) and assets, track shipments, prevent counterfeiting, control quality, monitor compliance, etc.
- **Retailers of restricted goods**: With Albus, these retailers can make sure each sale they make via a public blockchain is compliant, for example alcohol is sold only to customers of legal age.
- **Metaverses and GameFi projects**: As Metaverses and on-chain gaming projects usually involve financial transactions, such as sale of virtual assets, they need to be sure their users are of legal age. Albus offers an additional compliance layer through KYC verification of such users.
- **Web 2.0 projects**: Albus can become a valuable verification tool for any Web 2.0 platform that needs to know their users but wants to maintain a privacy-oriented approach.

> **Note** 
> 
> - Albus Protocol is designed as a blockchain-agnostic solution, which means it can be deployed on any public blockchain, regardless of whether it's EVM-compatible or not. Currently, it's deployed on Solana.
> - The architecture of Albus has been designed to guarantee service continuity, even beyond the lifespan of the initial company that coded and deployed Albus.
