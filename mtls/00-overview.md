# Learning mTLS — Roadmap

**Running example used in every phase:** the backend of a food-delivery app.

```
mobile app  →  API gateway  →  order-service  →  payment-service  →  ledger-service
                                     ↓
                              recommendation-service (a low-trust, third-party-ish service)
```

Concrete anchor we keep returning to: **customer places order #4471 for ₹450**, and `order-service` must call `payment-service` to capture that ₹450. Every phase re-uses this exact call with real values.

## A second thread running through the whole curriculum

Beyond mTLS's headline job (encrypting traffic and proving the *server* is who it says it is), we will keep pulling on one specific thread you asked about:

> **"When a request lands on payment-service, how does it know — provably — that order-service is the one who called, and not recommendation-service pretending to be it?"**

That is the *caller identity* problem, and mTLS answers it at the transport layer. We'll follow that thread from Phase 1 all the way into the handshake bytes in Phase 6.

## Phases

1. **Why mTLS exists** — the world of trusted networks, shared API keys and IP allowlists, and why each of them failed.
2. **Use cases** — where mTLS is the right tool (service-to-service auth, zero-trust meshes, partner/bank integrations, IoT), and where it's the wrong one.
3. **Architecture & HLD** — CAs, certificates, key pairs, trust stores, the handshake, and where identity actually lives.
4. **Where & how it's used** — sidecars vs. in-app TLS, gateway termination, cert issuance/rotation, and a hands-on example.
5. **Edge cases & failure handling** — expiry, revocation, clock skew, TLS termination at the LB, rotation storms, hostname vs. identity mismatch.
6. **Deep down mode** — the TLS 1.3 handshake byte by byte, `CertificateRequest` / `CertificateVerify`, chain validation, SPIFFE identities, session resumption and what it does to identity.

## Progress

See `progress.md`. Currently: **Phase 1 written, quiz pending.**

## Revision aids

- `glossary.md` — every key term with a one-line definition, at a glance.
- Key terms are **bolded** the first time they appear in each phase file.
- `quizzes/` — the MCQ checkpoint after each phase.

## Scope note

JWT is a *separate* technology with its own folder (`learning/jwt/`). It is deliberately not discussed here, even though it can also answer "who called me". We finish mTLS end-to-end first, then start JWT from scratch.
