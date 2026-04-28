# TIPs - Tsururun Implementation Possibilities

TIPs is a decentralized protocol specification inspired by Nostr's architecture, designed with a focus on cryptographic agility, fine-grained security controls, and formal specification management.

## Philosophy

TIPs explores an alternative design approach to decentralized social protocols. It is **not a replacement for NIPs**, nor does it aim to migrate users from existing systems. Both protocols serve different design priorities, and users should choose based on their needs:

- **NIPs**: Prioritizes simplicity, existing ecosystem, and rapid iteration
- **TIPs**: Prioritizes cryptographic flexibility, security formalization, and long-term maintainability

## Objectives

- Formal specification versioning with explicit dependency tracking
- Cryptographic algorithm negotiation and future-proof key management
- Operation-level authorization granularity
- Structured error handling with machine-readable codes
- Protocol capability negotiation

## Architecture

```
┌─────────────────────────────────────────────┐
│       TIPs Protocol Stack                   │
│                                             │
│  ┌────────────────────────────────────┐    │
│  │  Application Layer                │    │
│  │  - Fine-Grained Authorization     │    │
│  │  - Namespaced Content Types       │    │
│  │  - Structured Metadata            │    │
│  └─────────────┬──────────────────────┘    │
│                │                             │
│  ┌─────────────▼──────────────────────┐    │
│  │  Protocol Core                    │    │
│  │  - Multiformat Identities         │    │
│  │  - Algorithm Negotiation          │    │
│  │  - WebSocket JSON Messaging       │    │
│  └─────────────┬──────────────────────┘    │
│                │                             │
│  ┌─────────────▼──────────────────────┐    │
│  │  Optional: NIPs Interop Layer     │    │
│  │  - Read NIPs events               │    │
│  │  - Protocol bridge adapters       │    │
│  └────────────────────────────────────┘    │
└─────────────────────────────────────────────┘
```

## Design Principles

### Protocol Independence
TIPs is an independent protocol that shares conceptual similarities with NIPs (decentralized relays, public key identities) but makes different architectural choices where security or extensibility trade-offs exist.

### Specification Management
- SemVer versioning for each specification
- Explicit status tracking: `draft`, `stable`, `deprecated`, `obsolete`
- Dependency declarations between specifications
- Formal threat analysis for security-critical features

### Cryptographic Flexibility
- Algorithm negotiation (not fixed to secp256k1)
- Multiformat key encoding for future-proof identities
- Support for post-quantum cryptography research
- Key rotation and delegation mechanisms

### Security Formalization
- Operation-level authorization scopes
- Structured error responses with machine-readable codes
- STRIDE threat modeling requirement for high-risk specifications
- Compliance with OAuth 2.1, NIST SP 800, OWASP ASVS where applicable

### Developer Experience
- Comprehensive compliance test suites
- Reference implementations in multiple languages
- Clear migration paths between specification versions
- Transparent relay capability advertisement

## Numbering System

TIP numbers are organizational categories for specifications:

- **001-099**: Core Protocol (identity, messaging, relay protocol)
- **100-199**: Security & Authentication (authorization, key management)
- **200-299**: Content Management (event types, metadata)
- **300-399**: Developer Tools (testing, SDKs, debugging)
- **400-499**: Enterprise Features (compliance, audit, federation)
- **500-599**: Experimental (research, draft proposals)
- **9000+**: Implementation-specific extensions

## Roadmap

### Phase 1: Core Protocol
1. **TIP-001**: Protocol Foundation
   - Event structure with multiformat identities
   - WebSocket messaging protocol
   - Relay discovery and capability negotiation

2. **TIP-002**: Specification Metadata Standard
   - Version management framework
   - Dependency graph system
   - Status lifecycle definitions

3. **TIP-100**: Cryptographic Algorithm Framework
   - Supported algorithms registry (ed25519, secp256k1, dilithium3)
   - Algorithm negotiation protocol
   - Key format specifications

### Phase 2: Security Infrastructure
4. **TIP-101**: Structured Error Handling
   - Error code taxonomy
   - Machine-readable error responses
   - Client retry strategies

5. **TIP-102**: Fine-Grained Authorization
   - Operation-level scope definitions
   - Time-limited authorization tokens
   - Delegation mechanisms

6. **TIP-103**: Key Management Best Practices
   - Secure key storage patterns
   - Hardware security module integration
   - Key rotation procedures

### Phase 3: Developer Ecosystem
7. **TIP-300**: Compliance Test Suite
   - Protocol conformance tests
   - Interoperability test vectors
   - Security validation tests

8. **TIP-301**: Reference SDK Specifications
   - Client library requirements
   - Relay implementation guidelines
   - Bridge adapter specifications

9. **TIP-011**: Enhanced Relay Information
   - Capability advertisement format
   - Resource limit declarations
   - Policy transparency requirements

## Specification Format

Each TIP document follows this structure:

```yaml
TIP: 001
Title: Protocol Foundation
Status: draft | stable | deprecated | obsolete
Version: 1.0.0
Depends-On: []
Supersedes: []
Authors: [Name <email>]
Created: 2025-01-15
Updated: 2025-01-15
```

**Required Sections**:
- Abstract (1-2 paragraph summary)
- Motivation (why this specification exists)
- Specification (technical details)
- Security Considerations (threat analysis for high-risk TIPs)
- Test Vectors (example data for validation)
- Reference Implementations (links to code)

## Relationship with NIPs

TIPs and NIPs are **parallel protocols** with different design philosophies:

### Shared Concepts
- Decentralized relay architecture
- Public key-based identities
- WebSocket + JSON messaging
- Event-based content model

### Where TIPs Differs
- **Identity**: Multiformat keys (algorithm-agnostic) vs fixed secp256k1
- **Authorization**: Operation-level scopes vs connection-level auth
- **Extensibility**: Namespaced types vs numeric Kind ranges
- **Key Storage**: Secure enclave/HSM focus vs nsec standardization
- **Specification**: Formal versioning/dependencies vs community-driven iteration

### Interoperability
Optional bridge adapters can enable:
- TIPs clients reading NIPs events (read-only interoperability)
- Cross-protocol relays forwarding compatible event types
- User identity linking with cryptographic proofs

**Neither protocol is superior** - choose based on your priorities:
- NIPs: Proven ecosystem, simpler adoption, active community
- TIPs: Cryptographic flexibility, formal security, long-term evolution

## Contributing

This is an open research project exploring alternative protocol designs. Contributions are welcome:

1. **Propose Ideas**: Open GitHub issues for new TIP concepts
2. **Draft Specifications**: Use `TEMPLATE.md` to write detailed proposals
3. **Review Existing TIPs**: Provide technical feedback and security analysis
4. **Implement**: Build reference implementations or test tools
5. **Research**: Explore cryptographic primitives, protocol optimizations, or interoperability patterns

**Requirements for Draft TIPs**:
- Clear motivation and use cases
- Explicit dependency declarations
- Security threat analysis for auth/crypto-related specs
- At least one test vector or example implementation

## Links

- **Inspiration**: [Nostr Protocol (NIPs)](https://github.com/nostr-protocol/nips)
- **Standards References**:
  - [IETF RFCs](https://www.ietf.org/rfc/)
  - [NIST Cryptography Standards](https://csrc.nist.gov/publications)
  - [OWASP Application Security](https://owasp.org/www-project-application-security-verification-standard/)
- **Multiformat Specs**: [Multiformats](https://multiformats.io/)
