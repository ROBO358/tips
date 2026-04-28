# Protocol Analysis: NIPs and TIPs Comparison

## Document Purpose

This document analyzes the Nostr protocol (NIPs) to understand its design decisions, identifies areas where alternative approaches might be beneficial, and outlines how TIPs explores these alternatives. **This is not a critique of NIPs** - both protocols serve different goals and trade-offs.

## Surveyed NIPs

- NIP-01: Protocol foundation (events, signatures, relay protocol)
- NIP-11: Relay information (capabilities, limits)
- NIP-19: Bech32 encoding (npub/nsec/note, TLV)
- NIP-26: Delegated signing (unrecommended)
- NIP-33: Addressable events (merged into NIP-01)
- NIP-42: Client authentication (challenge-response)
- NIP-51: List management (mute, bookmarks, curation)
- NIP-65: Relay lists (read/write preferences)

## NIPs Design

### Decentralization
- Public key = identity (secp256k1, Schnorr)
- WebSocket connections to any relay
- Multi-relay fault tolerance

### Kind Ranges
- 0-99: Basic events
- 1000-9999: Special functions
- 10000-19999: Replaceable events
- 20000-29999: Ephemeral events
- 30000+: Addressable events (parameterized replaceable)

### Tag System
- Single-letter tags (a-z, A-Z): Indexed by relays
- Multi-letter tags: Freely definable

## Event Structure

```json
{
  "id": "SHA256(serialization)",
  "pubkey": "32-byte hex",
  "created_at": "unix timestamp",
  "kind": "0-65535",
  "tags": [["key", "value", ...]],
  "content": "string",
  "sig": "64-byte Schnorr"
}
```

Event ID: `SHA256([0, pubkey, created_at, kind, tags, content])`

## Relay Protocol

### Client → Relay
- `["EVENT", <event>]` - Publish
- `["REQ", <sub_id>, <filter1>, ...]` - Subscribe
- `["CLOSE", <sub_id>]` - End subscription

### Relay → Client
- `["EVENT", <sub_id>, <event>]` - Deliver event
- `["OK", <event_id>, <bool>, <message>]` - Accept/reject
- `["EOSE", <sub_id>]` - End of stored events
- `["CLOSED", <sub_id>, <message>]` - Subscription closed
- `["AUTH", <challenge>]` - Authentication request

### Filters
```json
{
  "ids": ["prefix"],
  "authors": ["pubkey"],
  "kinds": [1, 3],
  "#e": ["event-id"],
  "since": 1234567890,
  "until": 1234567999,
  "limit": 100
}
```

Multiple conditions = AND. Multiple filters = OR.

## Authentication (NIP-42)

Kind 22242 (ephemeral):
- Tags: `["relay", "wss://..."]`, `["challenge", "string"]`
- Use: DM gating, publish restrictions, subscription limits
- Multiple pubkeys per connection supported

## Encoding (NIP-19)

Bech32 (display only):
- `npub`: Public key
- `nsec`: Private key
- `note`: Event ID

TLV-enhanced:
- `nprofile`: pubkey + relay
- `nevent`: event ID + relay + author
- `naddr`: d-tag + kind + pubkey + relay

## Relay Capability (NIP-11)

HTTP endpoint with `Accept: application/nostr+json`:

```json
{
  "supported_nips": [1, 9, 11, 42],
  "software": "https://...",
  "limitation": {
    "max_message_length": 16384,
    "max_subscriptions": 20,
    "max_limit": 5000,
    "auth_required": true,
    "payment_required": false
  },
  "retention": [{"kinds": [0, 1, 3], "time": 2592000}],
  "fees": {"admission": [{"amount": 1000000, "unit": "msats"}]}
}
```

## NIPs Design Trade-offs

### Strengths (Why NIPs Works Well)

- **Simplicity**: Fixed secp256k1 eliminates negotiation complexity
- **WebSocket bidirectional communication**: Efficient real-time messaging
- **Kind ranges**: Clear feature separation
- **EOSE signal**: Clean history/streaming split
- **Machine-readable error prefixes**: Structured error handling foundation
- **Schnorr signatures**: Efficient and elegant cryptography
- **Challenge-response auth**: Stateless authentication model
- **Ephemeral events**: Privacy-conscious design
- **Bech32 encoding**: User-friendly key representation
- **TLV metadata**: Extensible encoding format
- **Community-driven iteration**: Fast adaptation to user needs

### Trade-offs (Where Alternative Approaches Exist)

These are not "weaknesses" but design choices that prioritize certain goals over others:

#### Specification Evolution
- **NIPs Choice**: Community-driven, flexible evolution without strict versioning
- **Trade-off**: Fast iteration vs formal dependency tracking
- **Examples**: Status ambiguity (NIP-26 "unrecommended"), spec migration (NIP-33 → NIP-01)

#### Cryptographic Commitment
- **NIPs Choice**: secp256k1 + Schnorr only, public key = identity
- **Trade-off**: Simplicity vs future cryptographic flexibility
- **Examples**: nsec standardization, no quantum migration path

#### Authorization Granularity
- **NIPs Choice**: Connection-level authentication (NIP-42)
- **Trade-off**: Simple implementation vs operation-level permissions
- **Examples**: Binary auth (all or nothing per connection)

#### Extensibility Constraints
- **NIPs Choice**: Fixed numeric Kind ranges (0-65535), single-letter tags (52 types)
- **Trade-off**: Easy indexing vs unlimited namespace expansion
- **Examples**: Potential Kind exhaustion, tag namespace limits

#### Error Handling
- **NIPs Choice**: Recommended error prefixes, not enforced
- **Trade-off**: Implementation freedom vs guaranteed parsability
- **Examples**: Inconsistent error formats across relays

## TIPs Design Philosophy

TIPs explores the **opposite end of the trade-off spectrum** in specific areas:

### Core Principles

**Protocol Independence**: Standalone protocol inspired by NIPs concepts, not an extension

**Formal Specification Management**: SemVer versioning, explicit status lifecycle, dependency declarations

**Cryptographic Agility**: Algorithm negotiation, multiformat identities, post-quantum research support

**Security Formalization**: STRIDE threat modeling, OAuth 2.1/NIST/OWASP compliance where applicable

**Developer Tooling**: Compliance test suites, structured errors (enforced), reference implementations

### Key Design Decisions

#### 1. Multiformat Identities (vs Fixed secp256k1)

**TIPs Approach**: Algorithm-agnostic identity encoding
```json
{
  "identity": {
    "algorithm": "ed25519",
    "pubkey": "multiformat-encoded-key",
    "version": "TIP/1.0"
  }
}
```

**Rationale**: Enables cryptographic evolution without protocol redesign

**Cost**: Additional negotiation complexity, larger message size

---

#### 2. Operation-Level Authorization (vs Connection-Level)

**TIPs Approach**: Fine-grained scopes per action
```json
{
  "authorization": {
    "scope": ["read:dm", "write:posts", "delete:own"],
    "expires": 1234567890
  }
}
```

**Rationale**: Least privilege principle, enables delegated client apps

**Cost**: More complex relay authorization logic

---

#### 3. Namespaced Event Types (vs Numeric Kinds)

**TIPs Approach**: String-based namespaces
```json
{
  "kind": "tip:social:post"
}
```

**Rationale**: Unlimited extensibility, clearer semantic meaning

**Cost**: Relay indexing requires opt-in namespace support

---

#### 4. Structured Errors (vs Freeform Messages)

**TIPs Approach**: Enforced error schema
```json
["ERROR", {
  "code": "E_RATE_LIMIT",
  "message": "Rate limit exceeded",
  "retry_after": 60,
  "details": {"limit": 100, "window": 3600}
}]
```

**Rationale**: Machine-parsable errors, consistent client UX

**Cost**: Less implementation flexibility for relay developers

---

### Protocol Comparison Table

| Aspect | NIPs | TIPs |
|--------|------|------|
| **Philosophy** | Simplicity first | Security formalization |
| **Identity** | secp256k1 fixed | Algorithm negotiation |
| **Event Types** | Numeric Kinds (0-65535) | Namespaced strings |
| **Authorization** | Connection-level (binary) | Operation-level (scoped) |
| **Errors** | Recommended prefixes | Enforced JSON schema |
| **Versioning** | Implicit evolution | Explicit SemVer |
| **Key Storage** | nsec standardized | HSM/WebAuthn focus |
| **Spec Process** | Community consensus | Formal proposal system |

**Neither approach is superior** - they optimize for different priorities.

---

### Architecture

```
TIPs Protocol Stack
├─ Application Layer
│  ├─ Namespaced event types (tip:social:post)
│  ├─ Fine-grained authorization scopes
│  └─ Structured metadata schemas
├─ Protocol Core
│  ├─ Multiformat identities (algorithm-agnostic)
│  ├─ WebSocket + JSON messaging
│  ├─ Capability negotiation (HELLO handshake)
│  └─ Structured error responses
└─ Optional Interoperability
   ├─ NIPs event reader (cross-protocol support)
   └─ Cross-protocol bridge adapters
```

---

### Example: TIPs Event Structure

```json
{
  "id": "multihash:sha3-256:AbCd...",
  "identity": {
    "algorithm": "ed25519",
    "pubkey": "ed25519-pub:XyZ...",
    "version": "TIP/1.0"
  },
  "timestamp": 1234567890,
  "kind": "tip:social:post",
  "authorization": {
    "scope": ["write:posts"],
    "expires": 1234567999
  },
  "metadata": {
    "reply_to": "event-id",
    "tags": ["photography", "travel"]
  },
  "content": "Hello, TIPs!",
  "signature": {
    "algorithm": "ed25519",
    "value": "base64-encoded-sig"
  }
}
```

**Key Differences from NIPs**:
- No fixed 32-byte hex pubkey
- Kind is a namespace string, not 0-65535 integer
- Authorization embedded in event (not just connection-level)
- Explicit algorithm declarations
- Structured metadata (not flat tags array)

---

### TIPs Specification Examples

**TIP-002: Specification Metadata**
```yaml
TIP: 001
Title: Protocol Foundation
Status: draft
Version: 1.0.0
Depends-On: []
Supersedes: []
Authors: [Name <email>]
Created: 2025-01-15
Updated: 2025-01-15
```

**TIP-100: Cryptographic Algorithm Framework**
```json
// Relay advertises supported algorithms
{
  "supported_algorithms": {
    "signature": ["ed25519", "secp256k1", "dilithium3"],
    "hash": ["sha3-256", "blake3"]
  }
}
```

**TIP-102: Fine-Grained Authorization**
```json
// Authorization token event
{
  "kind": "tip:auth:token",
  "authorization": {
    "scope": ["read:dm", "write:posts", "delete:own"],
    "expires": 1234567890,
    "delegated_from": "parent-identity"
  }
}
```

**TIP-101: Structured Error Handling**
```json
["ERROR", {
  "code": "E_RATE_LIMIT",
  "message": "Rate limit exceeded",
  "retry_after": 60,
  "details": {"limit": 100, "window": 3600}
}]
```

**TIP-005: Protocol Capability Negotiation**
```json
// Client → Relay handshake
["HELLO", {
  "protocol_version": "TIP/1.0",
  "supported_algorithms": ["ed25519"],
  "supported_tips": [1, 2, 100, 101, 102]
}]

// Relay → Client response
["WELCOME", {
  "relay_version": "relay-software/2.0",
  "supported_algorithms": ["ed25519", "secp256k1"],
  "supported_tips": [1, 2, 100, 101],
  "limitations": {
    "max_message_length": 32768,
    "max_subscriptions": 50
  }
}]
```

---

## Interoperability Considerations

### TIPs Reading NIPs Events

TIPs clients can optionally support reading NIPs events for cross-protocol interoperability:

```json
// NIPs event received by TIPs client
{
  "id": "sha256:AbCd...",
  "pubkey": "secp256k1:XyZ...",        // Internally converted to multiformat
  "created_at": 1234567890,
  "kind": 1,                            // Mapped to "nips:kind:1"
  "tags": [...],
  "content": "Hello from Nostr!",
  "sig": "schnorr:..."
}
```

**Internal Processing**:
1. Detect NIPs event format (32-byte hex pubkey)
2. Convert to multiformat: `secp256k1:nips:<pubkey>`
3. Map numeric Kind to namespace: `nips:kind:<N>`
4. Validate Schnorr signature
5. Display to user with "NIPs Event" source indicator

### Bridge Relays

Optional bridge relays can forward compatible events between protocols:

```
┌─────────────┐         ┌─────────────┐         ┌─────────────┐
│  TIPs       │◄────────┤   Bridge    ├────────►│  NIPs       │
│  Client     │  Read   │   Relay     │  Read   │  Client     │
└─────────────┘  Only   └─────────────┘  Only   └─────────────┘
                            │
                            ├─ Converts TIPs → NIPs (lossy)
                            └─ Forwards NIPs → TIPs (adds metadata)
```

**Limitations**:
- TIPs → NIPs conversion loses features (scoped auth, multiformat keys)
- Only compatible event types can cross the bridge
- User consent required for downgrade operations

---

## Implementation Roadmap

### Phase 1: Core Protocol Foundation
1. **TIP-001**: Protocol Foundation
   - Event structure with multiformat identities
   - WebSocket messaging protocol
   - Basic relay communication

2. **TIP-002**: Specification Metadata Standard
   - Version management framework
   - Dependency graph system
   - Status lifecycle (draft → stable → deprecated → obsolete)

3. **TIP-100**: Cryptographic Algorithm Framework
   - Algorithm registry (ed25519, secp256k1, dilithium3)
   - Negotiation protocol
   - Key format specifications

### Phase 2: Security Infrastructure
4. **TIP-101**: Structured Error Handling
   - Error code taxonomy
   - Machine-readable responses
   - Client retry strategies

5. **TIP-102**: Fine-Grained Authorization
   - Scope definitions (read/write/delete per resource)
   - Time-limited tokens
   - Delegation mechanisms

6. **TIP-103**: Key Management Guidelines
   - WebAuthn/Passkey integration
   - HSM support patterns
   - Key rotation procedures

### Phase 3: Developer Ecosystem
7. **TIP-300**: Compliance Test Suite
   - Protocol conformance tests
   - Interoperability test vectors
   - Security validation tests

8. **TIP-301**: Reference SDK Specifications
   - Client library requirements (Go, TypeScript, Rust)
   - Relay implementation guidelines
   - Optional: NIPs bridge adapter specs

9. **TIP-011**: Enhanced Relay Information
   - Capability advertisement
   - Resource limits transparency
   - Policy declarations

---

## Security Analysis Example: TIP-102 (Authorization)

### Assets at Risk
- **Private Keys**: Master identity keys (highest value)
- **Authorization Tokens**: Time-limited scoped credentials
- **Relay Policies**: Authorization enforcement logic
- **User Data**: Events protected by authorization scopes

### Threat Model (STRIDE)

#### Spoofing
- **Threat**: Attacker forges authorization tokens
- **Mitigation**: Cryptographic signatures on tokens, relay validates against known public keys

#### Tampering
- **Threat**: Modify token scope or expiration timestamp
- **Mitigation**: Token structure included in signature, any modification invalidates signature

#### Repudiation
- **Threat**: User denies performing privileged operation
- **Mitigation**: Relay audit logs with event ID + signature + timestamp

#### Information Disclosure
- **Threat**: Scope structure reveals permission patterns
- **Mitigation**: Standardized scope taxonomy (not organization-specific), encrypted relay-to-relay communication

#### Denial of Service
- **Threat**: Mass authorization token generation floods relay
- **Mitigation**: Rate limiting per pubkey, token expiration enforcement, connection limits

#### Elevation of Privilege
- **Threat**: Token with `read:dm` scope modified to `admin:delete:all`
- **Mitigation**: Strict scope parser, reject invalid/unknown scopes, least privilege defaults

### Compliance Standards
- **OAuth 2.1**: Scope-based authorization model
- **NIST SP 800-63B**: Authentication and lifecycle management
- **OWASP ASVS**: Authorization verification requirements
- **Principle of Least Privilege**: Default deny, explicit allow

---

## Differences Summary

### What TIPs Is NOT
- ❌ A replacement for NIPs
- ❌ A migration path away from Nostr
- ❌ A criticism of NIPs design choices
- ❌ An attempt to fragment the ecosystem

### What TIPs IS
- ✅ A parallel protocol exploring alternative trade-offs
- ✅ A research platform for decentralized protocol design
- ✅ A formalized approach to specification management
- ✅ Compatible with NIPs concepts (can coexist)

### When to Choose NIPs
- Existing Nostr ecosystem access is critical
- Simplicity and fast iteration are priorities
- Community-driven evolution model is preferred
- Proven relay/client implementations needed

### When to Consider TIPs
- Cryptographic agility is a requirement
- Formal security compliance is needed (enterprise, government)
- Operation-level authorization is essential
- Long-term protocol evolution research

---

## Next Steps for TIPs Development

1. **Specification Writing**
   - Draft TIP-001 (Protocol Foundation) with detailed event schema
   - Create TEMPLATE.md for future TIP proposals
   - Define formal dependency graph

2. **Prototype Implementation**
   - Minimal relay (Go) supporting TIP-001 core
   - Basic client (TypeScript) for testing
   - Compliance test harness (TIP-300 skeleton)

3. **Community Review**
   - Open GitHub for public discussion
   - Present at protocol design conferences
   - Seek cryptography expert review for TIP-100

4. **Interoperability Research**
   - Build NIPs→TIPs read adapter
   - Document lossy conversion constraints
   - Test with existing Nostr relays

5. **Security Audit**
   - Professional review of TIP-102 (Authorization)
   - Penetration testing of prototype relay
   - Formal verification of critical algorithms

---

## Conclusion

TIPs represents an **alternative design exploration** in the decentralized social protocol space. It prioritizes formal specification management, cryptographic flexibility, and security formalization over simplicity and ecosystem size.

**Both NIPs and TIPs have valid design rationales.** Users, developers, and relay operators should evaluate based on their specific requirements, not on claims of superiority.

The protocols can coexist through optional bridge adapters, and insights from TIPs development may inform future NIPs evolution (and vice versa).

---

## Glossary

### NIPs Terms
- **NIP**: Nostr Implementation Possibility (specification document)
- **Kind**: Numeric event type identifier (0-65535)
- **Ephemeral**: Events not stored by relays (Kind 20000-29999)
- **Replaceable**: Latest-only events per pubkey (Kind 10000-19999)
- **Addressable**: Parameterized replaceable events (Kind 30000+)
- **Schnorr**: Signature scheme used with secp256k1
- **Bech32**: Bitcoin SegWit address encoding format
- **TLV**: Type-Length-Value encoding for metadata
- **npub/nsec**: Bech32-encoded public/private keys
- **EOSE**: End Of Stored Events (relay→client signal)

### TIPs Terms
- **TIP**: Tsururun Implementation Possibility (specification document)
- **Multiformat**: Algorithm-agnostic encoding for keys/hashes
- **Scope**: Authorization permission (e.g., `read:dm`, `write:posts`)
- **HELLO/WELCOME**: Protocol handshake messages
- **Bridge Relay**: Adapter converting TIPs↔NIPs events
- **Namespace**: String-based event type (e.g., `tip:social:post`)

### Security Terms
- **STRIDE**: Threat modeling framework (Spoofing, Tampering, Repudiation, Information Disclosure, DoS, Elevation of Privilege)
- **HSM**: Hardware Security Module (secure key storage)
- **WebAuthn**: W3C standard for hardware-backed authentication
- **OAuth 2.1**: Authorization framework with scoped permissions
- **NIST SP 800**: US cryptographic standards series
- **OWASP ASVS**: Application Security Verification Standard
- **Least Privilege**: Security principle of minimal permissions

### Cryptography Terms
- **secp256k1**: Elliptic curve used by Bitcoin/Nostr
- **ed25519**: Edwards-curve Digital Signature Algorithm
- **dilithium3**: Post-quantum signature scheme (NIST finalist)
- **SHA-256/SHA3-256**: Cryptographic hash functions
- **BLAKE3**: Modern high-speed hash function
