# Converting an Anchor Program to a Confidential Arcium Program: Relay Offer Clone

## Overview

This document provides an in-depth technical explanation of transforming a standard Anchor (Solana) program into a confidential computing program using the Arcium framework. We focus on the "relay_offer_clone" functionality, demonstrating how sensitive data (e.g., offer IDs in cross-chain relays) is processed privately via Multi-Party Computation (MPC), ensuring privacy without compromising Solana's security.

## What We've Achieved

### Original Anchor Program (Non-Confidential)
- **Public Execution**: All data and computations are visible on-chain. Anyone can inspect inputs, intermediate steps, and outputs via Solana's blockchain explorer.
- **Transparency Trade-off**: While secure against tampering (via Solana's consensus), it lacks privacy. Sensitive data like offer IDs, bids, or financial details are exposed, risking front-running or manipulation in cross-chain scenarios.
- **Limitations**: In inter-intra chain relays, exposing offer details could lead to privacy breaches or economic attacks.
- **Example Workflow**:
  1. User submits a transaction with plaintext offer ID (e.g., `12345`).
  2. Program processes it publicly on Solana.
  3. Result is stored/emitted in plaintext, visible to all.

### Confidential Arcium Program
- **Private Execution**: Sensitive data is encrypted client-side, computations run off-chain in an MPC environment, and only encrypted results are emitted on-chain.
- **Privacy Preservation**: Only the user (with the decryption key) can access the original data. On-chain, only encrypted blobs and public metadata are visible, protecting against eavesdropping.
- **Enhanced Security**: Combines Solana's integrity with MPC's privacy, using threshold cryptography to ensure no single party learns secrets.
- **MPC Benefits**: Enables secure computation on encrypted data without decryption, ideal for confidential DeFi, auctions, or bridges.
- **Example Workflow**:
  1. User encrypts offer ID client-side using a shared secret.
  2. Encrypted data is queued on Solana.
  3. Off-chain MPC nodes clone/process the data securely.
  4. Encrypted result is finalized and emitted on-chain.
  5. User decrypts the result privately.

### Key Achievements
- **Successful Conversion**: "relay_offer_clone" now clones an offer ID confidentially, with tests passing for both encryption/decryption and MPC execution.
- **Integration**: Seamlessly blends on-chain Solana orchestration with off-chain MPC.
- **Scalability**: Supports complex cross-chain relays with privacy, enabling real-world confidential applications.
- **Validation**: End-to-end testing confirms the full flow: encrypt → queue → MPC → finalize → decrypt.

## In-Depth Technical Flow and How It Works

### Major Jargon and Concepts
- **MPC (Multi-Party Computation)**: A cryptographic technique allowing multiple parties to jointly compute a function on private inputs without revealing them. In Arcium, MPC nodes (e.g., 2 nodes) perform computations on encrypted data using threshold cryptography.
- **X25519**: An elliptic curve Diffie-Hellman key exchange algorithm for generating shared secrets securely over public channels.
- **Shared Secret**: A symmetric key derived from X25519, used for encryption/decryption between the client and the MPC environment (MXE).
- **Encryption/Decryption**: Uses RescueCipher (a symmetric cipher) for encrypting plaintext (e.g., offer ID) into ciphertexts (32-byte blobs) and vice versa.
- **PDA (Program-Derived Address)**: Solana's deterministic account addresses derived from seeds, used for secure, program-controlled accounts (e.g., MXE, mempool).
- **MXE (Multi-party Execution Environment)**: Arcium's core MPC runtime, managing encrypted computations across distributed nodes.
- **Computation Definition**: A blueprint for an MPC circuit, stored on-chain, defining inputs, outputs, and logic.
- **Queue/Callback/Finalize**: Phases in Arcium's lifecycle—Queue submits encrypted inputs, MPC executes, Finalize retrieves results via Callback.
- **Arcis**: Arcium's Rust-based DSL for defining confidential circuits (e.g., arithmetic on encrypted data).
- **Threshold Cryptography**: MPC method (e.g., via Cerberus backend) where operations require a threshold of nodes, ensuring security even if some are compromised.
- **Cerberus**: Arcium's MPC backend for secure, distributed computation.

### End-to-End Flow with Technical Details

The flow is client-driven, with Solana as the on-chain coordinator and Arcium's MPC as the off-chain executor. Here's the step-by-step process for "relay_offer_clone":

1. **Client-Side Encryption (User Preparation)**:
   - User generates a private key using X25519: `const privateKey = x25519.utils.randomSecretKey();`.
   - Derives public key: `const publicKey = x25519.getPublicKey(privateKey);`.
   - Fetches MXE's public key (from Solana): `const mxePublicKey = await getMXEPublicKey(provider, programId);`.
   - Computes shared secret: `const sharedSecret = x25519.getSharedSecret(privateKey, mxePublicKey);`.
   - Initializes cipher: `const cipher = new RescueCipher(sharedSecret);`.
   - Prepares plaintext (e.g., offer ID `12345` as BigInt): `const plaintext = [BigInt(12345)];`.
   - Generates nonce (16-byte random): `const nonce = randomBytes(16);`.
   - Encrypts: `const ciphertext = cipher.encrypt(plaintext, nonce);` → Produces 32-byte encrypted blobs (e.g., `ciphertext[0]` for the offer ID).
   - **Why?** Ensures data is private from submission. Shared secret allows only the user and MXE to decrypt.

2. **On-Chain Initialization (Setup Computation Definition)**:
   - Program calls `init_relay_offer_clone_comp_def` to create a Computation Definition PDA.
   - Uses `init_comp_def(ctx.accounts, true, 0, None, None)` to register the circuit with finalize_during_callback=true (auto-finalize after MPC).
   - Stores metadata on-chain (e.g., circuit hash, parameters), but no sensitive data.
   - **Why?** Defines the MPC blueprint; PDA ensures secure, deterministic access.

3. **On-Chain Queue (Submit Encrypted Computation)**:
   - Program invokes `relay_offer_clone` with args: `pub_key`, `nonce`, `ciphertext[0]` (encrypted offer ID).
   - Maps to Arcis types: `Argument::EncryptedU64(ciphertext_offer_id)` for the input.
   - Calls `queue_computation(ctx.accounts, offset, args, None, vec![callback_ix])` to submit to mempool.
   - Queues the computation on Solana, triggering off-chain MPC.
   - **Why?** On-chain acts as a secure queue; encrypted inputs ensure privacy during transit.

4. **Off-Chain MPC Execution (Confidential Computation)**:
   - Arcium nodes (e.g., 2 nodes via Docker) pull the queued computation.
   - Using Cerberus, nodes jointly decrypt inputs using the shared secret (derived from pub_key and MXE key).
   - Execute Arcis circuit: `relay_offer_clone(input_ctxt)` decrypts `RelayOfferInput { offer_id }`, performs "cloning" (copy), re-encrypts as `RelayOfferOutput { cloned_offer }`.
   - No plaintext is exposed; operations are on encrypted values.
   - **Why?** MPC ensures computation happens without revealing secrets, even to nodes.

5. **On-Chain Finalize and Callback (Retrieve Results)**:
   - After MPC, the finalize transaction calls `relay_offer_clone_callback`.
   - Receives `ComputationOutputs<RelayOfferCloneOutput>`; on success, extracts encrypted output.
   - Emits `RelayOfferClonedEvent { clonedOffer: encrypted_result, nonce }`.
   - **Why?** Bridges off-chain results back on-chain securely; event allows client to fetch without polling.

6. **Client-Side Decryption (User Verification)**:
   - Client listens for `relayOfferClonedEvent`.
   - Decrypts: `const decrypted = cipher.decrypt([event.clonedOffer], event.nonce)[0];`.
   - Verifies: `expect(decrypted).to.equal(BigInt(12345));`.
   - **Why?** Only the user with the shared secret can decrypt; ensures end-to-end privacy.

### Example: Cloning an Offer ID
- **Input**: Offer ID `12345`.
- **Encryption**: `cipher.encrypt([12345], nonce)` → `encrypted_offer = [u8;32]`.
- **Queue**: On-chain TX with `encrypted_offer`, `pub_key`, `nonce`.
- **MPC**: Nodes compute `cloned = offer_id` (confidentially) → `encrypted_cloned = [u8;32]`.
- **Callback**: Emit `RelayOfferClonedEvent { clonedOffer: encrypted_cloned, nonce }`.
- **Decryption**: `cipher.decrypt([encrypted_cloned], nonce)` → `12345`.
- **Result**: User gets cloned ID privately; on-chain only sees encrypted blobs.

## System Design and Architecture

### High-Level Architecture
Arcium splits execution: Solana for public coordination, MPC for private computation.

```mermaid
graph TD
    subgraph Client["Client Layer (User)"]
        A["🔐 Encrypt/Decrypt Data"]
    end
    subgraph OnChain["On-Chain Layer (Solana)"]
        B["📋 Queue Computations<br/>Manage PDAs"]
    end
    subgraph MPC["MPC Layer (Arcium)"]
        C["🔄 Threshold Crypto<br/>Shared Secrets"]
    end
    subgraph Nodes["Off-Chain Nodes (Cerberus)"]
        D["🖥️ Distributed Execution"]
    end
    subgraph Circuits["Arcis Circuits"]
        E["⚙️ Confidential Logic"]
    end
    subgraph Runtime["MXE Runtime"]
        F["🐳 Docker Containers"]
    end

    A -->|"Encrypted I/O"| B
    A -->|"X25519 Keys"| C
    B -->|"Trigger MPC"| C
    C -->|"Secure Ops"| D
    D -->|"Execute"| E
    E -->|"Runtime"| F
    F -->|"Results"| D

    style Client fill:#e1f5fe
    style OnChain fill:#f3e5f5
    style MPC fill:#fff3e0
    style Nodes fill:#e8f5e8
    style Circuits fill:#fce4ec
    style Runtime fill:#f1f8e9
```

- **Client Layer**: Handles encryption/decryption; interacts via Solana RPC.
- **On-Chain Layer**: Solana program with Arcium macros; manages queues, callbacks, PDAs.
- **Off-Chain Layer**: Distributed MPC nodes; execute circuits securely.
- **Security**: Threshold cryptography ensures no single node breaches privacy.

### Client-Side Encryption Process
```mermaid
flowchart TD
    A(["👤 User Input<br/>Offer ID: 12345"]) --> B(["🔑 Generate X25519<br/>Private Key"])
    B --> C(["🔓 Derive Public Key"])
    C --> D(["🌐 Fetch MXE Public Key<br/>from Solana"])
    D --> E(["🤝 Compute Shared Secret"])
    E --> F(["🛡️ Initialize RescueCipher"])
    F --> G(["📝 Prepare Plaintext<br/>[BigInt(12345)]"])
    G --> H(["🎲 Generate Nonce<br/>16-byte Random"])
    H --> I(["🔒 Encrypt Data<br/>cipher.encrypt()"])
    I --> J(["📦 Output: Encrypted Blob<br/>[u8;32]"])

    style A fill:#bbdefb
    style B fill:#c8e6c9
    style C fill:#c8e6c9
    style D fill:#fff9c4
    style E fill:#ffcdd2
    style F fill:#ffcdd2
    style G fill:#d1c4e9
    style H fill:#d1c4e9
    style I fill:#ffab91
    style J fill:#a5d6a7
```

### On-Chain Queue Process
```mermaid
flowchart TD
    A(["📥 Encrypted Input"]) --> B(["🚀 Invoke Instruction<br/>relay_offer_clone"])
    B --> C(["🔗 Map Arguments<br/>pub_key, nonce, ciphertext"])
    C --> D(["📤 Call queue_computation"])
    D --> E(["💾 Submit to Mempool PDA"])
    E --> F(["⚡ Trigger Off-Chain MPC"])

    style A fill:#e3f2fd
    style B fill:#f3e5f5
    style C fill:#f3e5f5
    style D fill:#fff3e0
    style E fill:#fff3e0
    style F fill:#ffccbc
```

### Off-Chain MPC Execution
```mermaid
flowchart TD
    A(["📋 Queued Computation<br/>in Mempool"]) --> B(["🖥️ Nodes Pull Task"])
    B --> C(["🔓 Cerberus: Joint Decryption"])
    C --> D(["⚙️ Execute Arcis Circuit<br/>relay_offer_clone"])
    D --> E(["📊 Decrypt Input<br/>RelayOfferInput {12345}"])
    E --> F(["📋 Perform Cloning<br/>cloned = offer_id"])
    F --> G(["🔒 Re-Encrypt Output<br/>RelayOfferOutput"])
    G --> H(["📤 Return Encrypted Result"])

    style A fill:#e8f5e8
    style B fill:#e8f5e8
    style C fill:#fff9c4
    style D fill:#fff9c4
    style E fill:#d1c4e9
    style F fill:#d1c4e9
    style G fill:#ffab91
    style H fill:#a5d6a7
```

### On-Chain Finalize and Callback
```mermaid
flowchart TD
    A(["✅ MPC Result Ready"]) --> B(["🔄 Finalize Transaction"])
    B --> C(["📞 Call Callback<br/>relay_offer_clone_callback"])
    C --> D(["📥 Receive Outputs<br/>ComputationOutputs"])
    D --> E(["✔️ Match Success<br/>Extract encrypted_output"])
    E --> F(["📢 Emit Event<br/>RelayOfferClonedEvent"])

    style A fill:#c8e6c9
    style B fill:#f3e5f5
    style C fill:#f3e5f5
    style D fill:#fff3e0
    style E fill:#fff3e0
    style F fill:#ffccbc
```

### Client-Side Decryption
```mermaid
flowchart TD
    A(["👂 Listen for Event<br/>relayOfferClonedEvent"]) --> B(["📥 Receive Event<br/>clonedOffer, nonce"])
    B --> C(["🔓 Decrypt Data<br/>cipher.decrypt()"])
    C --> D(["📊 Output: Decrypted Value<br/>12345"])
    D --> E(["✅ Verify Result<br/>expect().to.equal()"])

    style A fill:#e3f2fd
    style B fill:#e3f2fd
    style C fill:#ffcdd2
    style D fill:#a5d6a7
    style E fill:#a5d6a7
```

### Full End-to-End Flow Diagram
```mermaid
sequenceDiagram
    participant U as 👤 User (Client)
    participant S as 📋 Solana On-Chain
    participant M as 🖥️ Arcium MPC Nodes
    participant C as ⚙️ Arcis Circuit

    U->>U: 🔒 Encrypt Offer ID 12345 → 📦 Encrypted Blob
    U->>S: 🚀 Queue relay_offer_clone TX
    S->>M: ⚡ Trigger MPC via Mempool
    M->>C: ⚙️ Execute Circuit: Clone 12345
    C->>M: 📤 Return Encrypted Cloned Result
    M->>S: 🔄 Finalize & Callback
    S->>U: 📢 Emit Event with Encrypted Result
    U->>U: 🔓 Decrypt → ✅ Verify 12345
```

### How Confidential Computation Works
- **Encryption**: Client encrypts inputs with RescueCipher using shared secret (X25519-derived).
- **MPC Execution**: Nodes use threshold crypto to operate on ciphertexts without decryption. Arcis defines operations (e.g., copy for cloning).
- **Decryption**: Only client can decrypt outputs; MPC nodes never see plaintext.
- **Security Model**: Relies on MPC assumptions—no trust in individual nodes, only in the protocol.
- **Performance**: Off-chain MPC offloads compute from Solana, enabling scalable privacy.

```mermaid
graph LR
    A(["📝 Plaintext Input: 12345"]) --> B(["🔒 Encryption<br/>RescueCipher"])
    B --> C(["📦 Encrypted Blob"])
    C --> D(["🖥️ MPC Nodes<br/>Threshold Crypto"])
    D --> E(["⚙️ Arcis Circuit<br/>Execution"])
    E --> F(["📦 Encrypted Output"])
    F --> G(["🔓 Decryption<br/>Client Only"])
    G --> H(["📊 Plaintext Result: 12345"])

    style A fill:#e3f2fd
    style B fill:#ffcdd2
    style C fill:#fff9c4
    style D fill:#e8f5e8
    style E fill:#fce4ec
    style F fill:#fff9c4
    style G fill:#ffcdd2
    style H fill:#a5d6a7
```

## Common Patterns and Best Practices

### Workflow Pattern
1. Define Arcis circuit for logic.
2. Use Anchor macros for on-chain hooks.
3. Encrypt inputs client-side.
4. Queue on Solana.
5. MPC executes securely.
6. Finalize/callback emits encrypted results.
7. Decrypt client-side.

### Command Patterns
- `arcium build`: Compile circuits/programs.
- `arcium localnet`: Start environment.
- `arcium test`: Validate full flow.

### Best Practices
- Minimize on-chain data; encrypt everything sensitive.
- Handle `ComputationOutputs::Failure` in callbacks.
- Test encrypt/decrypt cycles thoroughly.
- Use strong keys; monitor MPC nodes.

This setup enables powerful, privacy-preserving blockchain applications.</content>
<parameter name="filePath">relay_clone_offer.md