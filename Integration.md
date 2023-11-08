This section will guide you through integrating Albus into your workflow. The on-chain part is implemented in Rust, while the off-chain part is built with TypeScript.

>**Note**: Web3 protocols (business users) are referred to as service providers in this section. For all definitions, please refer to the [Glossary](https://github.com/mfactory-lab/albus/wiki/Glossary#for-developers).

# On-chain component (Rust)

## Installation

Add this code to install the `albus-verifier` crate.

```toml
[dependencies]
albus-solana-verifier = "0.1.2"
```

## Usage

### Verify user's compliance on-chain

This method verifies on-chain that a proof request is valid (not expired) and verified. If it is, Albus proceeds to execute the code. If it's not, Albus returns an error.

#### Example

```rust
use albus_solana_verifier::AlbusCompliant;

AlbusCompliant::new(&ctx.accounts.proof_request)

  // (Optional) checks association with a user
  .with_user(ctx.accounts.sender.key("<USER_ADDRESS>"))

  // (Optional) checks association with a policy
  .with_policy(ctx.accounts.policy.key("<POLICY_ADDRESS>"))
  .check()?;
```

### Find a proof request's address

This method finds an address of a proof request .

It's a non-unique address of an account created on-chain when a user requests a Compliance Certificate on the frontend of the Albus application. It's associated with a specific user, policy, and service provider. It can be found by addresses of the user and the policy it is associated with.

#### Example

```rust
let user = Pubkey::new("<USER_ADDRESS>");
let policy = Pubkey::new("<POLICY_ADDRESS>");
// (Optional) finds a policy's address by a service provider's address and policy's code
let (policy, _) = albus_solana_verifier::find_policy_address(&service, "<POLICY_CODE>");

let (proof_request, _) = albus_solana_verifier::find_proof_request_address(&policy, &user);
```

### Find a policy's address

This method finds an address of a policy by its code stored in our database.

#### Example

```rust
let service = Pubkey::new("SERVICE_PROVIDER_ADDRESS");
// (Optional) finds a service provider's address by its code
let (service, _) = find_service_provider_address("service_provider_code");

let (policy, _) = albus_solana_verifier::find_policy_address(&service, "<POLICY_CODE>");
```

### Find a service provider's address

This method finds an address of a service provider by its unique code stored in our database.

#### Example

```rust
let (service_provider, _) = albus_solana_verifier::find_service_provider_address("<SERVICE_PROVIDER_CODE>");
```

# Off-chain component (TypeScript)

## Installation

Install the `@albus/sdk` package (`yarn` and `npm` package managers can also be used).

**Note**: the SDK version may vary.

### Install via CLI

```shell
npm install @albus-finance/sdk@^0.2
```

### Install via package.json

```npm
"@albus-finance/albus-sdk": "^0.2"
```

## Usage

### Initialize the Albus client (in a browser)

```ts
const network = clusterApiUrl("devnet")
const wallet = window.solana // Phantom crypto wallet
const client = AlbusClient.fromWallet(new Connection(network), wallet)
```

### Initialize the Albus client (on a validator node)

```ts
const network = clusterApiUrl("devnet")
const keypair = Keypair.fromSecretCode('...')
const client = AlbusClient.fromKeypair(new Connection(network), keypair)
```

### Find all Compliance Certificates by specific criteria

```ts
const certificates = client.proofRequest.find({
  // Specify criteria
})
```

### Create a proof request

```ts
client.proofRequest.create({ serviceCode: string, policyCode: string })
```

#### Example

```ts
import { SERVICE_CODE, POLICY_CODE } from '@/config'

// Finds a service provider's code via a list of all service providers
const services = await client.service.find()
const service = services.find(s => s.data.code === '<SERVICE_PROVIDER_CODE>') // Other parameters can also be searched: for example, name and address
const serviceCode = service?.data?.code ?? SERVICE_CODE

// Find a policy's code via a list of all policies
const policies = await albus.client.policy.find({ serviceCode })
const policy = policies.find(p => p.data.code === '<POLICY_CODE>') // Other parameters can also be searched: for example, name and address
const policyCode = policy.data.code ?? POLICY_CODE

await client.proofRequest.create({ serviceCode, policyCode })
```

### Generate a ZK Proof for a proof request

```ts
const props = {
  proofRequest: PublicKey,
  vc: PublicKey,
  userPrivateKey: Uint8Array,
}
await client.proofRequest.fullProve(props)
```

#### Example

```ts
const certificates = await client.proofRequest.find()
const certificate = certificates[0] // The first Certificate is used
const proofRequest = certificate.address

const ekp = Keypair.fromSeed('seed phrase used to generate a decryption key when creating the credential...')
const decryptionKey = ekp.secretKey

const credentials = await client.credential.loadAll({ decryptionKey }) // Loads all user's credentials
const credential = credentials[0] // The first credential is used
const vc = credential.address

const props = { proofRequest, vc, userPrivateKey }
await client.proofRequest.fullProve(props)
```

>**Important**:
>
>- **`credential`**: each Certificate is associated with a policy used to verify compliance of users, so not every credential can be used.
>
>- **`decryptionKey`**: a key used to encrypt credentials when they were created. If you use a wrong key, you won't be able to verify a Certificate.

#### Props

Data passed to the `fullProve` method:

- `proofRequest`: address of the proof request to be verified.
- `vc`: address of the credential to be used to verify the proof request.
- `userPrivateKey`: a key for decrypting the credential (each credential is stored in encrypted form).

### Delete a Certificate

```ts
await client.proofRequest.delete({ proofRequest: PublicKeyInitData})
```

#### Example

```ts
const certificate = certificates[0] // The first Certificate is used
const proofRequest = certificate.address

await client.proofRequest.delete({ proofRequest })
```

### Load all credentials

```ts
const credentials = await client.credential.loadAll({ 
  decryptionKey: [
      // bytes
  ],
})
```

> **Note**:
> `decryptionKey` is a `secretKey` used to encrypt and decrypt credentials (randomly generated).

#### Example

```ts
import { Keypair } from '@solana/web3.js'

// Seed phrase used to generate a decryption key when creating the credential
const ekp = Keypair.fromSeed('seed phrase...')

await client.credential.loadAll({ 
  decryptionKey: ekp.secretKey,
})
```

### Revoke a credential

```ts
await client.credential.revoke({ mint: PublicKeyInitData })
```

> **Note**: credential NFTs can only be deleted using the `revoke` method.

#### Example

```ts
const credential = credentials[0] // The first credential is used
const mint = credential.address

await client.credential.revoke({ mint })
```

### Load all service providers

```ts
const services = await client.service.find()
```

### Find a service provider by its address

```ts
const { publicKey } = useAnchorWallet()
const service = services.filter(s => s.data?.authority.toBase58() === publicKey.value?.toBase58())
```

### Update a service provider

```ts
const props = {
  name: "",
  website: "", 
  secretShareThreshold: 2,
  trustees: [PublicKey.default()],
  contactInfo: {
    kind: 0,
    value: "...",
  },
  serviceProvider: PublicKey.default(),
  newAuthority: PublicKey.default(),
}

await client.service.update(props)
```

#### Example

```ts
const props = {
  name: 'Albus Defi',
  website: 'https://defi.albus.finance/',
  secretShareThreshold: 2,
  contactInfo: {
    kind: 1,
    value: 'test@email',
  },
  serviceProvider: "ArrNHy59LQ3E9VczX7B3YQiN2AK4A9dbEPKeFU8kq1P8",
  newAuthority: '7dkvaBTSHxqUHc9uvN7VBeL1yKHUngStv7C96dgkzXAK',
  trustees: ['6GkdHy59LQ3E9VczX7B3YQiN2AK4A9dbEPKeFU8kq1P8', 'nRg3aBTSHxqUHc9uvN7VBeL1yKHUngStv7C96dgkzXAK']
}

client.service.update(props)
```

#### Props

Data passed to the `update` method:

- `name`: service provider's name.
- `website`: service provider's website.
- `secretShareThreshold`: the number of shares into which a decryption key is split under a secret sharing scheme.
- `contactInfo`:
  - `kind`: contact type.
  - `value`: contact info.
- `serviceProvider`: service provider's address.
- `newAuthority`: address of a new authority.
- `trustees`: addresses of Trustees.

#### Сontact types

- `0`: Telegram
- `1`: email
- `2`: Discord

### Load all Trustees

```ts
const trustees = await client.trustee.find()
```

### Add a Trustee for a service provider

```ts
await client.service.update({ 
  serviceProvider: PublicKey.default(), 
  trustees: [
      // Public keys
  ],
})
```

#### Example

```ts
await client.service.update({ serviceProvider: PublicKey.default(), trustees })
```

#### Props

Data passed to the `update` method:

- `serviceProvider`: service provider's address.
- `trustees` : addresses of Trustees.

### Load all circuits

```ts
await client.circuit.find()
```

### Load all policies

```ts
const policies = client.policy.find({ serviceCode: "..." })
```

>**Note**: `serviceCode` can be found in the `service` entity.

### Create a policy

```ts
const props = {
  circuitCode: "",
  serviceCode: "",
  code: "",
  description: "",
  expirationPeriod: 0,
  name: "",
  retentionPeriod: 0,
  rules: [
      // ...
  ] as Array<{
    key: string;
    value: string | number | bigint;
    label?: string;
  }>
}

client.policy.create(props)
```

#### Example

```ts
const circuits = await client.circuit.find()
const circuitCode = circuits.find(c => c.data.code === 'agePolicy')

const serviceCode = service.data.code
const props = {
  circuitCode,
  code: 'age_policy_code',
  description: 'Age policy description',
  expirationPeriod: 31622400, 
  name: 'Swap for users over 18 years old',
  retentionPeriod: 2142300,
  rules: [
    {
      key: "minAge",
      value: "18",
      label: "" // (Optional) additional information
    },
      {
      key: "maxAge",
      value: "60",
      label: "" // (Optional) additional information
    },
  ],
  serviceCode
}

client.policy.create(props)
```

#### Props

Data passed to the `create` method:

- `circuitCode`: code of the circut you are using.
- `code`: any name at your discretion.
- `description`: optional description of your service provider (max. 64 characters).
- `name`: service provider's name (max. 30 characters).
- `expirationPeriod`: period in seconds after which a Certificate expires and is no longer valid.
- `retentionPeriod`: time in seconds during which user data provided as proof of compliance is retained for regulatory purposes.
- `serviceCode`: service provider's code.
- `rules`: specific requirements of the policy.

### Update Policy

```ts
const props = {
  circuitCode: string,
  code: string,
  description: string,
  expirationPeriod: number,
  name: string,
  retentionPeriod: number,
  rules: Array<{
    key: string;
    value: string | number | bigint;
    label?: string;
  }>,
  serviceCode: string
}

client.policy.update(props)
```

> **Note**: The props are the same as above (create a policy).

### Delete policy

```ts
const serviceCode = service.data.code // Service provider's code
const policy = policies[0] // The first policy is used
const code = policy.data.code // Policy's code

client.policy.delete({ serviceCode: string, code: string })
```

#### Example

```ts
const props = {
  serviceCode: 'testDefi',
  code: 'testDefiPolicy'
}
client.policy.delete(props)
```
