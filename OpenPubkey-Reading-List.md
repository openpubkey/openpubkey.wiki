This is a list of papers and documentation helpful to understanding OpenPubkey and related ideas

## Papers

[OpenPubkey: Augmenting OpenID Connect with User held Signing Keys](https://eprint.iacr.org/2023/296) 
- Original description of the OpenPubkey paper. Currently only discusses OpenPubkey for user identity, but not workload identity.

[Reducing Trust in Automated Certificate Authorities via Proofs-of-Authentication](https://arxiv.org/abs/2307.08201)
- Designs a JWT Ledger in SigStore to solve the OP (OpenID Provider) public key rotation problem. Very useful for using OpenPubkey in SigStore.
- Introduces GQ signatures to prevent ID Token replay attacks when ID Tokens are used for the software signing. We use this approach for workload identity signatures.

[Guillou and Quisquater, A “Paradoxical” Indentity-Based Signature Scheme Resulting from Zero-Knowledge, Crypto 1988](https://link.springer.com/content/pdf/10.1007/0-387-34799-2_16.pdf)
- Original paper from 1988 describing GQ signatures. Warning: uses some out of date terminology.

[OIDC^2: Open Identity Certification with OpenID Connect](https://arxiv.org/abs/2307.16607)
- Describes an alternative approach to getting identity held public keys into OpenID Connect. Critical difference between $OIDC^2$ and OpenPubkey is that proposing adding this functionality at the OPs.

[Sigstore: Software Signing for Everybody](https://dl.acm.org/doi/10.1145/3548606.3560596)

## Standards (OpenID Connect)

[OpenID Connect Core 1.0 incorporating errata set 1](https://openid.net/specs/openid-connect-core-1_0.html)
- Canonical description of the OpenID Connect standard.
  
[OpenID Connect Discovery 1.0 incorporating errata set 1](https://openid.net/specs/openid-connect-discovery-1_0.htm)
- Canonical description of the OpenID Connect discovery standard.

[RFC 5785: Defining Well-Known Uniform Resource Identifiers (URIs)](https://datatracker.ietf.org/doc/html/rfc5785)
- Canonical description of the well-known configuration URIs: https://<issuer>/.well-known/openid-configuration

## Standards (Verifiable Credentials)

[OpenID Connect UserInfo Verifiable Credentials - Draft 00](https://openid.net/specs/openid-connect-userinfo-vc-1_0-00.html)
- Draft standard for adding a verifiable credentials userinfo endpoint to OpenID Providers (OP)
- Section 6 proposes a mechanism for solving OP public key rotation


## Standards (The Update Framework)

[The Update Framework Specification Version: 1.0.33](https://theupdateframework.github.io/specification/latest/)

[TAP: 18 -  Ephemeral identity verification using sigstore's Fulcio for TUF developer key management](https://github.com/theupdateframework/taps/blob/master/tap18.md)
