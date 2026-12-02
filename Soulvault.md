# ByteMe CTF 26 – Soul Vault

**Category:** Cryptography  
**Technique:** RSA Common Modulus Attack  
**Competition:** ByteMe CTF 26 – OWASP PCCOE

## Challenge Overview

The challenge involved an RSA encryption scenario in which the same secret was encrypted using two different public exponents while retaining a shared modulus.

The provided parameters included:

- A shared RSA modulus \(n\)
- Public exponent \(e_1 = 65537\)
- Public exponent \(e_2 = 65539\)
- Two corresponding ciphertexts, \(c_1\) and \(c_2\)

The objective was to recover the original plaintext.

## Vulnerability

The key observation was that both ciphertexts were generated using the same RSA modulus and plaintext.

When two public exponents are coprime, the common modulus attack can recover the plaintext without factoring the modulus.

## Technical Approach

RSA encryption is defined as:

\[
c_1 = m^{e_1} \bmod n
\]

\[
c_2 = m^{e_2} \bmod n
\]

Since the two public exponents are coprime, the Extended Euclidean Algorithm can be used to find integers \(a\) and \(b\) satisfying:

\[
a e_1 + b e_2 = 1
\]

For the given exponents:

\[
32769(65537)-32768(65539)=1
\]

Therefore:

\[
m = c_1^{32769}\cdot c_2^{-32768} \bmod n
\]

The negative exponent is handled using a modular multiplicative inverse.

This provides a way to recover the original plaintext directly from the ciphertexts.

## Key Takeaways

- Reusing an RSA modulus with different coprime public exponents can expose the plaintext.
- RSA security depends on correct parameter usage, not simply choosing a large modulus.
- The Extended Euclidean Algorithm is useful for identifying relationships between cryptographic parameters.
- The common modulus attack demonstrates why key generation and management practices matter.

## Result

The challenge was approached using the RSA common modulus attack.

**Flag:** The flag reported during the original solving discussion was:

`OWASP{v0rm1r_tw1st3d_rsa_l34ks_th3_s0ul}`

This value should be verified against the original challenge before treating it as a confirmed flag.

## Further Work

- Reconstruct the solution using the original numerical parameters.
- Include a reproducible Python implementation.
- Verify the recovered plaintext against the challenge environment.
