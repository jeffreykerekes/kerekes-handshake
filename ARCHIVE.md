# The Kerekes Handshake — Archive Note

The Kerekes Handshake was a protocol for making a claim worth relying on.

Most claims, on a resume, in a property disclosure, in a sales listing, are puffery: legally inert, and priced accordingly. The Handshake bound a specific claim to its primary evidence and had the claimant sign the binding. Three things changed when the claimant did. The claim became a representation: specific, factual, signed, no longer marketing language a court waves off as embellishment. Reliance on it became justifiable, because the protocol's stated purpose was to replace the counterparty's verification burden with an inspectable evidence chain. And lying acquired an expected cost: a false claim inside a signed registry is a documented, attributable, premeditated misrepresentation, supporting reliance damages that, where the debt was obtained by fraud, are generally not dischargeable in bankruptcy.

The product was never just verification. It was deterrence: a signer filters himself before anyone else has to.

The honest limit belongs here, stated plainly: this protocol does not prove that evidence is authentic, and a motivated actor can fabricate evidence and sign it. It does not need to prove authenticity to work. Deterrence does not require that lying be impossible. It requires that lying be attributable, actionable, and expensive in expectation. That is the whole design.

The technology was always the replaceable part. The conversion requires a commitment device with three properties: a claim attributable to a signer, fixed at a point in time, and bound to evidence a counterparty can inspect. The reference implementation used PGP signatures, SHA-256 hashes, and static files, because they are open, free, and sufficient. Technologies date. The conversion from puffery to representation does not, because it is a legal and economic process, not a cryptographic one.

## Where it stands

The protocol specification was published in March 2026 ([whitepaper v1.6.1](https://github.com/jeffreykerekes/kerekes-handshake), released CC BY-SA 4.0) and ran as a reference implementation on this site through 2026. The standalone specification is now frozen at v1.6.1 in the [project repository](https://github.com/jeffreykerekes/kerekes-handshake), and the original reference pages are preserved here as an archived experiment.

The underlying practice [continues directly on this site](https://jeffreykerekes.com/verify/architecture.md) without the external protocol layer: a PGP-signed, hash-chained manifest of every file, DNS-anchored key proofs, machine-readable contact cards, and explicit authorized-account assertions. For current verification, see [jeffreykerekes.com/verify/](https://jeffreykerekes.com/verify/).

## Lineage and acknowledgment

This work sits in a shared, cooperative experiment in online digital veracity: how a person proves, from primary documents, that a domain, a key, and a body of claims belong together. Practitioners whose patterns this site follows and learns from include [Yarmo Mackenbach](https://yarmo.eu) ([Keyoxide](https://keyoxide.org) and the Ariadne identity proofs), [Molly White](https://www.mollywhite.net) ([explicit anti-impersonation registries](https://www.mollywhite.net/verify)), [Filippo Valsorda](https://filippo.io) (transparency-logged cryptographic releases), [Gwern Branwen](https://gwern.net) (archival durability and epistemic care), and [Aaron Parecki](https://aaronparecki.com) and [Tantek Çelik](https://tantek.com) ([IndieWeb](https://indieweb.org), the personal domain as identity). Each goes deeper in one direction; this site combines their patterns at small scale, with zero server-side state.

Jeffrey Kerekes, December 2026
