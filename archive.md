# The Kerekes Handshake — Archive Note

The Kerekes Handshake was an experiment in binding a claim to its evidence.

The idea was simple. Most claims stand alone: a line on a resume, a statement in a listing, with nothing behind it a checker can inspect. The Handshake bound a specific claim to its primary evidence and had the claimant sign the binding. That does not decide whether the evidence is sufficient, or whether the claim is any good. That judgment belongs to whoever evaluates it. What the binding does is make the pairing attributable and checkable, so if the evidence was not what the claim said it was, the person who relied on the pairing has a record of exactly what was represented, and by whom.

The honest limit belongs here, stated plainly: this does not prove that evidence is authentic, and a motivated actor can fabricate evidence and sign it. A signature shows who vouched for a file and that it has not changed since signing, not that its contents are true. Signature timestamps are whatever the signer's clock said.

The technology was always the replaceable part. The practice needs three properties: a claim attributable to a signer, bound to evidence a counterparty can inspect, on a record that is harder to quietly revise than an ordinary web page. The reference implementation used PGP signatures, SHA-256 hashes, and static files, because they are open, free, and sufficient. I am not a lawyer, a cryptographer, or a computer scientist. The protocol framing was more than I could defend, so I froze the specification, kept the practice, and dropped the claim.

## Where it stands

The protocol specification was published in March 2026 ([whitepaper v1.6.1](https://github.com/jeffreykerekes/kerekes-handshake), released CC BY-SA 4.0) and ran as a reference implementation on this site through 2026. The standalone specification is now frozen at v1.6.1 in the [project repository](https://github.com/jeffreykerekes/kerekes-handshake), and the original reference pages are preserved here as an archived experiment.

The underlying practice [continues directly on this site](/verify/about-this-site.md) without the external protocol layer: a PGP-signed, hash-chained manifest of the site's files, DNS-anchored key proofs, machine-readable contact cards, and explicit authorized-account assertions. For current verification, see [/verify/](/verify/).

## Lineage and acknowledgment

This work sits in a shared, cooperative experiment in online digital veracity: how a person proves, from primary documents, that a domain, a key, and a body of claims belong together. Practitioners whose patterns this site follows and learns from include [Yarmo Mackenbach](https://yarmo.eu) ([Keyoxide](https://keyoxide.org) and the Ariadne identity proofs), [Molly White](https://www.mollywhite.net) ([explicit anti-impersonation registries](https://www.mollywhite.net/verify)), [Filippo Valsorda](https://filippo.io) (transparency-logged cryptographic releases), [Gwern Branwen](https://gwern.net) (archival durability and epistemic care), and [Aaron Parecki](https://aaronparecki.com) and [Tantek Çelik](https://tantek.com) ([IndieWeb](https://indieweb.org), the personal domain as identity). Each goes deeper in one direction; this site combines their patterns at small scale, with zero server-side state.

Jeffrey Kerekes, December 2026
