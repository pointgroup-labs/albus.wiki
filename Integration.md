This section will guide you through integrating Albus into your workflow. The on-chain part is implemented in Rust, while the off-chain part is built with Typescript.

# On-chain

## Installation

To begin, you need to install the `albus-verifier` crate.

Example:

```toml
[dependencies]
albus-verifier = "0.1.1"
```

## Usage

- Verify user compliance on-chain.

This method conducts on-chain verification that a Certificate Request is valid (not expired) and verified. If it is, Albus proceeds to execute the code. It it's not, Albus returns an error. You can optionally specify a user's address to ensure that the Certificate Request is associated with this user.

Example:

```rust
albus_verifier::check_compliant(&zkp_request_account_info, None)?;

// (Optional) specify a user's address to check association with the Certificate Request
albus_verifier::check_compliant(&zkp_request_account_info, Some(user.key()))?;
```

***

- Find a Certificate Request address by a service code, circuit address, and/or user's address.

Certificate Request address is not unique. It's generated for a specific circuit, service, and user. If a user has passed verification earlier, the Certificate Request will exist and its address will be retrieved. This method finds an address assigned to a certain Certificate Request.

`<SERVICE_PROVIDER_CODE>`: a service provider's unique code from our on-chain database.

Example:

```rust
let ALBUS_PROGRAM_ID = albus_verifier::program_id();

// Set the user's address
let user = &Pubkey::new();

// Set the Albus circuit address
let circuit = &Pubkey::new();

// Find the service provider's address
let (service_provider, _) = albus_verifier::find_service_provider_address(&ALBUS_PROGRAM_ID, "<SERVICE_PROVIDER_CODE>");

// Find the Certificate Request address
let (zkp_request_addr, _) = albus_verifier::find_zkp_request_address(&ALBUS_PROGRAM_ID, &service_provider, &circuit, &user);
```

***

- Find a service provider's address based on its code:

This method finds an address of a service provider based on its unique code.

`<SERVICE_PROVIDER_CODE>`: is a service provider's unique code from our on-chain database.

Example:

```rust
let ALBUS_PROGRAM_ID = albus_verifier::program_id();
let (service_provider, _) = albus_verifier::find_service_provider_address(&ALBUS_PROGRAM_ID, "<SERVICE_PROVIDER_CODE>");
```

# Off-chain

## Installation

First, you need to install the `@albus/sdk` package (`yarn` and `npm` package managers can also be used):

```
pnpm add @albus/sdk
```

## Usage

- Initialize the Albus client.

The Albus client utilizes the Anchor framework and requires an Anchor provider.

Example:

```typescript
import { AnchorProvider, Wallet, web3 } from '@project-serum/anchor'
import { AlbusClient } from '@albus/sdk'

// Initialize the Anchor provider
const payerKeypair = Keypair.fromSecretKey([])
const opts = AnchorProvider.defaultOptions()
const provider = new AnchorProvider(
  new web3.Connection(web3.clusterApiUrl('mainnet-beta'), opts),
  new Wallet(payerKeypair),
  opts,
)

// Initialize the Albus client
const client = new AlbusClient(provider)
```

***

- Verify user compliance off-chain.

This method checks if a user has a valid (not expired) and verified Certificate Request based on a circuit address and service provider's code. You can enable full ZKP verification process the ZKP by setting `full` to `true`. The full ZKP verification refers to the process of verifying a ZK proof through a circuit, both on-chain and off-chain.

Example:

```typescript

// Set the Albus circuit address
const circuit = "<CIRCUIT_ADDRESS>"

// Set the user's address
const user = "<USER_ADDRESS>"

// (Optional) set to `true` for full ZK proof verification process
const full = false

// Verify user compliance
await client.checkCompliance({ serviceCode: '...', circuit, user, full })
```

***

- Verify a Certificate Request based on a its address.

This method conducts verification of a Certificate Request based on its address.

Example:

```typescript
await client.verifyZKPRequest("<ZKP_REQUEST_ADDRESS>")
```

***

- Verify a Certificate Request based on a service provider's code and circuit address.

This method conducts verification of a Certificate Request based on a service provider's code and circuit address.

`<SERVICE_PROVIDER_CODE>`: a service provider's unique code from our on-chain database.

Example:

```typescript
await client.verifySpecific("<SERVICE_PROVIDER_CODE>", "<CIRCUIT_ADDRESS>", "<OPTIONAL_USER_ADDRESS>")
```

***

- Verify a ZK proof based on its address.

This method conducts verification of a ZK proof based on its address.

Example:

```typescript
await client.verifyProof("<ADDRESS>")
```

***

- Prove an existing Certificate Request.

This method proves an existing Certificate Request based on a ZK proof NFT address. In case of success, the Certificate Request's status is set to "verified."

Example:

```typescript

// Set the Certificate Request address
const zkpRequest = "<ZKP_REQUEST_ADDRESS>"

// Set the ZK proof address (NFT)
const proofMint = "<ZK_PROOF_ADDRESS>"

// Prove the Certificate Request
await client.prove({ zkpRequest, proofMint })
```

***

- Create a new Certificate Request.

This method creates a Certificate Request based on a circuit address and service provider's code. You can optionally set time in seconds during which the Certificate Request will be available.

`<SERVICE_PROVIDER_CODE>`: a service provider's unique code from our on-chain database.

Example:

```typescript
const { signature } = await client.createZKPRequest({
  serviceCode: "<SERVICE_PROVIDER_CODE>",
  circuit: "<CIRCUIT_ADDRESS>",
  // (Optional) expiration in seconds
  expiresIn: 0
})
```

***

- Find a Certificate Request address by a service code, circuit address, and/or user's address.

Certificate Request address is not unique. It's generated for a specific circuit, service, and user. If a user has passed verification earlier, the Certificate Request will exist and its address will be retrieved. This method finds an address assigned to a certain Certificate Request.

`<SERVICE_PROVIDER_CODE>`: a service provider's unique code from our on-chain database.

Example:

```typescript
// Find the service provider's address
const service = client.getServiceProviderPDA('<SERVICE_PROVIDER_CODE>')

// Set the circuit address
const circuit = "<CIRCUIT_ADDRESS>"

// Set the user's address
const user = "<USER_ADDRESS>"

// Find the Certificate Request address
const zkpRequestAddr = client.getZKPRequestPDA(service, circuit, user)
```

***

- View Certificate Request information by loading it based on its address.

This methods loads a Certificate Request and displays its information, e.g. status, owner, associated circuit.

Example:

```typescript
const zkpRequest = await client.loadZKPRequest("<ZKP_REQUEST_ADDRESS>")
```

***

- Find Certificate Requests based on a user's address.

This method finds all Certificate Requests associated with a user. You can optionally specify a circuit and/or service provider as filters.

Example:

```typescript
const user = "<USER_ADDRESS>"

// (Optional) filter by a circuit`
const circuit = undefined

// (Optional) filter by a service provider
const serviceProvider = undefined

// Find all Certificate Requests
const data = await client.searchZKPRequests({ user, circuit })
```

***

- Delete a specific Certificate Request.

This method deletes a Certificate Request based on its address.

Example:

```typescript
const { signature } = await client.deleteZKPRequest({ zkpRequest: "<ZKP_REQUEST_ADDRESS>" })
```