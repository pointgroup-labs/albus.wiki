# What is Albus?

Albus is a blockchain protocol that verifies compliance of users with
predefined policies of decentralized finance (DeFi) services while
preserving user anonymity and privacy. These policies can be based on
internal guidelines of DeFi services or be derived from applicable
regulations, such as know-your-customer (KYC) and anti-money laundering
(AML) rules. DeFi policies may encompass any combination of
requirements, such as age, jurisdiction, and banking account
information. A DeFi lending platform, for instance, may require that
users meet a minimum age limit and be free from sanctions.

To maintain user privacy, which is a cornerstone of the crypto
ecosystem, Albus employs the zero-knowledge proof (ZKP) technology. This
enables the protocol to verify compliance without accessing or
disclosing any personally identifiable information that could jeopardize
user anonymity.

As a Self-Sovereign Identity (SSI) mechanism, Albus ensures secure
compliance verification through a series of encryption and ZKP-based
steps, all while keeping users\' personal information confidential.
Importantly, all user data managed by Albus is either encrypted or
stored in such a way that the protocol itself has no access to it.

Currently in its minimum viable product (MVP) stage, Albus is an ongoing
project that will continue to expand and improve its functionality over
time.

The on-chain implementation imposed certain restrictions. For instance,
if verification were to be conducted on-chain only, it would require
thousands of transactions. Albus integrates a set of on- and off-chain
modules to ensure a seamless workflow.

# Self-Sovereign Identity (SSI)

Traditional digital identity management often relies on centralized
identity providers, such as Facebook or Google, which leaves personal
data of users vulnerable to hacking attacks and leaks. Additionally,
some providers have been known to gather personal information without
user consent.

The SSI model was originally developed to address these concerns by
decentralizing digital identity management based on the blockchain
technology. The conventional SSI model involves three actors: the
issuer, the holder, and the verifier. They interact with each other in a
trusted manner to facilitate secure, fraud-proof verification of users\'
digital identities, allowing users full ownership and control over their
digital identity data. With SSI, users can share only the information
they choose, without depending on third parties.

Albus incorporates a modified version of the SSI model to comply with
anti-money laundering (AML) regulations, as complete control over
digital identity data may conflict with these requirements. For
instance, if a user (the holder) under scrutiny deleted their data, a
law enforcement organization with a valid court order would be unable to
verify their transactions. To address this issue, the holder entity has
been expanded to include the Albus Trustee, an entity holding a
threshold key used for encryption of personal data.

# Threshold encryption

Albus employs threshold cryptography to encrypt and decrypt user data
obtained from a know-your-customer (KYC) provider. Three private keys
are distributed between the user, Albus, and the Albus Trustee, and only
two of them are used to decrypt the personal data.

If a fiscal or law enforcement organization presents a legitimate
request for user data, the information can be decrypted and accessed
using the keys held by Albus and by the Albus Trustee. The user can also
access their personal data by combining their key with the one held by
Albus.

# Zero-knowledge proofs (ZKP)

In order to maintain user privacy throughout the verification process,
Albus utilizes the zero-knowledge proof (ZKP) technology called
zk-SNARK. This is a cryptographic method of proving that a statement is
true without revealing the statement itself. In the case of Albus, it
allows the protocol to confirm that a user complies with a specific
policy without giving away any other information.

The proving system leverages cryptographic circuits that represent DeFi
policies. The circuits are created using Circom, a circuit programming
language. Groth16, an optimized implementation of zk-SNARK, uses these
circuits in combination with encrypted user data to create
zero-knowledge proofs. A circuit takes user data as input and processes
it through a series of logical operations to generate a proof that
confirms user compliance with an applicable policy.