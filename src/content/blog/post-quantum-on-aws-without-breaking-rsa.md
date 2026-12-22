---
title: "Moving from RSA 4096 to post-quantum on AWS without breaking existing workloads"
description: "How to add ML-KEM and ML-DSA next to an existing RSA 4096 setup on AWS, which services support them today, and what happened when I tested old and new clients against a server with both certificates."
date: 2026-12-22
tags: ["aws", "security", "pki", "post-quantum", "tls", "kms"]
draft: false
---

If you run an RSA 4096 PKI and someone asks about post-quantum, it is tempting to look at elliptic curve as the next step up. It won't help here, because Shor's algorithm breaks ECC as well as RSA, and a longer RSA key doesn't fix that either. ECDSA has smaller keys and signs faster, so there are still reasons to use it, but if you move to it for quantum safety you will end up doing the migration twice.

There are two replacements, and they do separate jobs. ML-KEM (FIPS 203) replaces ECDHE for agreeing on the session key in a TLS connection. ML-DSA (FIPS 204) replaces RSA and ECDSA for signatures, which covers certificates and signed code. Data at rest that is encrypted with AES-256 can stay as it is.

I would plan these as two pieces of work. Key exchange comes first, since traffic recorded today can be decrypted later once the hardware exists, and that is already a problem for anything that has to stay secret for ten years or so. Signatures can mostly wait, because nobody can go back and forge a TLS handshake that finished last year. Long-lived trust is the exception, for example a 20-year root CA or firmware on a device that you can't update.

There is also a deadline now. NIST published the final version of [IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) in October 2026, and it deprecates RSA and ECC after 2030 and disallows them after 2035. The most sensitive US federal systems have to move sooner, by the end of 2030 for key exchange and the end of 2031 for signatures. A root CA created today with a 20-year validity will still be around after all of those dates.

## Key exchange on the load balancer

You can do this part today without touching your certificates. On an ALB it means changing the listener's security policy to `ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09`.

![An updated client connects to an Application Load Balancer with ML-KEM plus ECDHE, and an older client connects with ECDHE only. The load balancer has a new security policy and the same RSA certificate, and the app behind it does not change](./images/pqc-aws-key-exchange.png)

That policy adds hybrid groups such as `X25519MLKEM768`, which combine classical ECDH with ML-KEM so that an attacker would have to break both of them. A client that doesn't support ML-KEM falls back to a classical group, and TLS 1.2 clients can still connect.

Set the policy explicitly in your infrastructure code. The console picks the post-quantum policy by default, but the CLI, CloudFormation and CDK still [default to `ELBSecurityPolicy-2016-08`](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/describe-ssl-policies.html), which has no post-quantum groups.

Before you switch, compare the new policy with the one you have now. The `Res` version removes the CBC ciphers along with TLS 1.0 and 1.1, so a very old client could fail for reasons that have nothing to do with ML-KEM. If you still have clients like that, there are post-quantum versions of the `Ext1`, `Ext2` and `1-0` policies, and you can leave the cipher cleanup for another change. It's also worth testing from behind your corporate firewall, since AWS warns that some devices doing deep packet inspection may block the new handshake.

The overhead is small. When AWS [measured it against KMS](https://aws.amazon.com/blogs/security/ml-kem-post-quantum-tls-now-supported-in-aws-kms-acm-and-secrets-manager/), the handshake grew by about 1,600 bytes and throughput dropped by 0.05% with connection reuse, or 2.3% when every request opened a new connection.

To see whether clients are using it, turn on ALB connection logs and look at the `tls_keyexchange` field, which will also tell you who is still on classical key exchange. Calls from your own code to AWS APIs depend on the SDK version, because the client has to offer ML-KEM before AWS can choose it.

## Running a second CA for signatures

AWS Private CA has [supported ML-DSA](https://aws.amazon.com/about-aws/whats-new/2025/11/aws-private-ca-post-quantum-digital-certificates/) since November 2025. The key algorithm of a CA is set when you create it and can't be changed afterwards, so you leave the RSA hierarchy alone and create a new root and issuing CA next to it.

![Two AWS Private CA hierarchies running in parallel. The RSA 4096 root and issuing CA keep serving existing workloads. A separate ML-DSA root and issuing CA serve KMS code signing and IAM Roles Anywhere. Client trust stores hold both roots, and the ML-DSA root is added there first](./images/pqc-aws-parallel-cas.png)

Existing workloads keep renewing from the RSA side, and the two hierarchies have nothing in common except the trust stores that hold both roots. I would use ML-DSA-87 for the root, since it has to last the longest, and ML-DSA-65 for the issuing CA and the leaf certificates. Two more general-purpose CAs cost $800 a month before you issue anything, so I would wait until there is a workload ready to use them.

Support is uneven at the moment:

| Workload | ML-DSA today |
| --- | --- |
| Code signing with KMS and Private CA | Yes |
| IAM Roles Anywhere | Yes, with credential helper 1.8.0 or later |
| mTLS between services you run | Yes, if both ends support it (for example OpenSSL 3.5+) |
| Certificates on ALB or NLB, or in ACM | No, [RSA and ECDSA only](https://aws.amazon.com/blogs/security/quantum-resistant-signing-on-aws-part-2-enforce-your-ml-dsa-algorithm-policy-with-scps-and-iam/) |
| Client certificates verified by ALB mTLS | No, [RSA and ECDSA only](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/mutual-authentication.html) |
| Phones, printers, network gear, old TPMs | Assume no until the vendor confirms it |

Anything marked "no" stays on RSA for now, and you will probably be running both hierarchies for several years.

## What happened with old and new clients

A server that you manage yourself can hold an RSA certificate and an ML-DSA certificate at the same time. In TLS 1.3 the client sends a list of the signature algorithms it accepts, and the server uses that to pick a certificate. You might expect the old clients to have problems with this, so I set up OpenSSL 3.5.9 with both certificates and connected to it with a few different clients.

| Client | Trusts RSA root only | Trusts both roots |
| --- | --- | --- |
| macOS system Python (LibreSSL 2.8.3) | Works, uses RSA | Works, uses RSA |
| OpenSSL 3.5.9, forced to TLS 1.2 | Works, uses RSA | Works, uses RSA |
| Go 1.27.3 | Fails | Works, uses ML-DSA |
| Python on OpenSSL 4.1.0 | Fails | Works, uses ML-DSA |
| Node on OpenSSL 3.5.9 | Fails | Works, uses ML-DSA |

The old clients had no trouble at all. Go, Python and Node failed because they advertise ML-DSA support by default, so the server sent them the ML-DSA certificate, and they had no root to verify it with.

This means the new root has to be in every trust store before any server starts using a certificate issued under it. An old client may not be able to use that root, but having it there is usually harmless. LibreSSL kept working in my test with the ML-DSA root in its bundle, although I would still check this with the oldest client you have.

You can also cross-sign the new root with the old RSA one, which saves you from updating trust stores on clients that already understand ML-DSA. It does nothing for old clients, and the chain is only as strong as the RSA signature in it, so I would treat it as a temporary measure.

ML-DSA certificates are also a lot bigger. In the same setup the RSA 4096 leaf was 1,349 bytes and the ML-DSA-65 leaf was 5,566. With hybrid key exchange, the client read 3,249 bytes during the handshake with the RSA certificate and 10,263 with the ML-DSA one. I wouldn't worry about that inside a data centre, but it could be a problem for small devices on slow links.

## Starting with code signing

Code signing is a good first workload because you usually control both the signer and the verifier, and because signatures on releases tend to be trusted for years. The private key stays in KMS:

```bash
aws kms create-key --key-spec ML_DSA_65 --key-usage SIGN_VERIFY

aws kms sign --key-id "$KEY_ID" --message fileb://manifest.json \
  --message-type RAW --signing-algorithm ML_DSA_SHAKE_256
```

`RAW` messages are limited to 4,096 bytes. For a larger file you can sign a small manifest of hashes instead, or compute the 64-byte value that FIPS 204 calls mu and send that with `EXTERNAL_MU`.

If other people need to verify the signature, put it in a CMS file together with a code-signing certificate from Private CA. AWS has [a full example in Java](https://aws.amazon.com/blogs/security/post-quantum-ml-dsa-code-signing-with-aws-private-ca-and-aws-kms/). Verifying it doesn't need any AWS access, only OpenSSL 3.5 or later and the root certificate:

```bash
openssl cms -verify -in app.p7s -inform DER -content app.bin \
  -CAfile root-g2.pem -purpose any -binary -out /dev/null
```

While you still have older verifiers, publish an RSA signature and an ML-DSA signature as two separate files. I tried putting both in one CMS file, and although OpenSSL 3.5 accepted it, an older LibreSSL (3.3.6) rejected the whole file, including the RSA signature it could have checked.

## The order I would follow

1. Make a list of your CAs, certificates, TLS endpoints and signing keys, with an owner for each and how long the data or signature has to stay safe. Move whatever you can to TLS 1.3 while you are at it, because post-quantum key exchange doesn't work on anything older.
2. Change the load balancer policies one listener at a time. If something breaks, put the old policy name back.
3. Automate certificate renewal and make sure you have a way to push a new root to every client. This will probably take longer than everything else on the list, and you would want it even without post-quantum.
4. Create the ML-DSA hierarchy when the first workload is ready for it, and distribute the root.
5. Move workloads over one by one, starting with code signing, and keep the RSA side running until the logs show that nobody is using it.

If you are building a new private CA right now and your devices can only validate RSA, then RSA 4096 is still the right choice. I would just make sure that adding a second root later is something you have planned for.

These algorithms are also fairly new. In November, Anthropic published [new quantum algorithms for lattice problems](https://www.alphaxiv.org/abs/2611.quantum-algorithms-module-lattices), which is the kind of math that both ML-KEM and ML-DSA are built on. The authors say their algorithms aren't practical against the parameter sets we use, and AWS [hasn't changed its migration plan](https://aws.amazon.com/blogs/security/aws-post-quantum-cryptography-migration-plan/) because of it. I still see it as a good reason to use the hybrid groups, and to get step 3 done early in case we have to swap algorithms again.
