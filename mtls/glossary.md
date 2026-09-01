# Glossary — mTLS

> Look-at-a-glance: every key term with a one-line definition. Grouped by the phase that introduced it, in learning order. For depth, see the phase files.

## Phase 1 — Why it exists
- **Perimeter security** — the model where everything inside the network is trusted and security is enforced only at the boundary ("castle-and-moat").
- **Encryption in transit** — protecting data from being read or modified while it moves over the network.
- **Caller identity** — proving which specific workload made a call, as opposed to merely encrypting it.
- **TLS** — Transport Layer Security; the protocol that encrypts a connection and lets one side prove its identity to the other.
- **One-way TLS** — the standard web deployment where only the server presents a certificate and the client stays anonymous.
- **X.509 certificate** — a signed document binding an identity (a name) to a public key.
- **Private key** — the secret half of a key pair; never leaves the machine, and possessing it is what actually proves the certificate's identity.
- **Certificate Authority (CA)** — a trusted issuer that signs certificates, so verifiers need only trust the CA instead of every party.
- **API key / shared secret** — a static string known to both sides where knowing the string *is* the authentication.
- **Bearer token** — a credential that grants access to whoever presents it, with no check that the presenter is its rightful owner.
- **Spoofing** — impersonating another identity, e.g. by setting its header or replaying its stolen secret.
- **IP allowlist** — authenticating a caller by its network address; breaks under ephemeral IPs and identifies a host rather than a workload.
- **Lateral movement** — an attacker who compromised one low-value system using its network access to reach high-value systems.
- **Zero trust** — the model that assumes the network is hostile everywhere, so every request is authenticated and authorized on its own merits.
- **Strong identity** — an identity backed by a secret that cannot be copied out and replayed by whoever finds it.
- **mTLS (mutual TLS)** — a TLS connection where both sides present certificates and verify each other, so the server learns the client's identity cryptographically.
- **Client certificate** — the X.509 certificate presented by the connecting party to prove *its* identity.
- **Proof of possession** — proving you hold a private key by signing a fresh connection-specific challenge, instead of sending a copyable secret.

## Phase 2 — Use cases
- (pending)

## Phase 3 — Architecture & HLD
- (pending)

## Phase 4 — Where & how used
- (pending)

## Phase 5 — Edge cases
- (pending)

## Phase 6 — Deep dive
- (pending)
