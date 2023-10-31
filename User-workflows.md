# Business user workflow

To use Albus to verify its end users, a Web3 protocol has to set a policy that incorporates the requirements for them, and assign Trustees that will participate in a secret sharing scheme (for definitions, please refer to the [Glossary](https://github.com/mfactory-lab/albus/wiki/Glossary)).

![Business user workflow](https://github.com/mfactory-lab/albus/blob/main/docs/assets/business-flow.png)

The Web3 protocol visits the [Albus application website](https://app.albus.finance/), connects a wallet, and enters as a business.

*If it's not onboarded*, Albus displays a form that the Web3 protocol needs to fill out to request onboarding. Once onboarded, the Web3 protocol defines a policy and assigns Trustees.

After that, an end user who wants to use the service this policy applies to will have to prove compliance with it. To do this, this user has to pass verification with an Issuer, obtain a digital credential from it, and receive a Compliance Certificate that will confirm their eligibility to use the service.

# End user workflows

End users can use Albus to obtain and manage Compliance Certificates for services of Web3 protocols they want to transact with. They can also use Albus to digitise physical documents and store them in the form of digital credentials that they can use later.

There are 3 scenarios for end users in Albus:

- **Wizard**: obtaining a Compliance Certificate through a wizard after requesting a service on a Web3 protocol's website and getting redirected to Albus.
- **Request for Certificate**: manually requesting a Compliance Certificate on the dashboard.
- **Document digitisation**: digitising a physical document and storing it as a credential for later use.

## Wizard

When an end user visits a Web3 protocol's website and requests its service, for example a token swap from a DeFi protocol, the Web3 protocol redirects the user to the [Albus application website](https://app.albus.finance/). At the website, the user has to complete a quick wizard to prove compliance with the policy this Web3 protocol has set for the requested service. After proving it, the user will receive a Compliance Certificate confirming their eligibility for the service.

![Diagram for wizard workflow](https://github.com/mfactory-lab/albus/blob/main/docs/assets/user-flow1.png)

After getting redirected to the Albus application website, the user connects a wallet, enters as a user, and starts interacting with the quick wizard.

*If the user already has a valid Certificate for the service*, they proceed to use it.

*If the Certificate has expired or is missing but the user has a digital credential containing the required data*, this data is automatically used to conduct compliance verification and issue a Certificate for the user.

*If the user doesn't have a required digital credential*, they undergo verification with a chosen Issuer. After the verification, the Issuer issues the digital credential that is stored as NFT on-chain and controlled by the user. Then this credential is used to verify the user's compliance and issue a Certificate.

## Request for Certificate

An end user can request a Compliance Certificate for a service of a Web3 protocol directly on the Albus dashboard to save the effort of visiting its website and requesting the service there only to be redirected back to Albus.

![Diagram for Certificate request workflow](https://github.com/mfactory-lab/albus/blob/main/docs/assets/user-flow2.png)

An end user enters Albus as a user, and pushes the **New Certificate** button on the **Dashboard** tab to request a Compliance Certificate manually. The user selects a Web3 protocol and its policy that applies to the service the user wants to use. Then the user chooses a digital credential with the data required for compliance verification.

*If the user already has a valid Certificate for the service*, they proceed to use it.

*If the Certificate has expired or is missing but the user has a digital credential containing the required data*, this data is automatically used to conduct compliance verification and issue a Certificate for the user.

*If the user doesn't have a required digital credential*, they undergo verification with a chosen Issuer. After the verification, the Issuer issues the digital credential that is stored as NFT on-chain and controlled by the user. Then this credential is used to verify the user's compliance and issue a Certificate.

## Document digitisation

An end user can use Albus to digitise their physical documents and use their digital forms within the Albus ecosystem as needed.

![Diagram for document digitisation workflow](https://github.com/mfactory-lab/albus/blob/main/docs/assets/user-flow3.png)

An end user enters Albus as a user, and pushes the **New Credential** button on the **Dashboard** tab. The user chooses an Issuer, passes verification, and obtains a digital credential that is stored as NFT on-chain and controlled by the user.

After that, the user can use data from the digital credential to prove compliance with policies of different Web3 protocols.
