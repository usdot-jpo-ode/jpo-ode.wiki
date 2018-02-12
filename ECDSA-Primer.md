## Summary

In the context of cryptography, the elliptic-curve digital signing algorithm (ECDSA) is the message signing algorithm chosen for CV deployment. This algorithm uses elliptic curve cryptography to generate a unique number, called a signature, that is appended to messages. ECDSA uses points along a curve to represent keys that are used for signing and verification purposes.

## Definitions

**secp256r1** 

The standard ECDSA implementation chosen for CV deployments. This defines a proven prime from which all public/private keys are predictably derived. Uses a random curve.

**secp256k1** 

The standard ECDSA implementation chosen by BitCoin. More documentation is present on this standard, so examples are taken from this. Uses the Koblitz curve y<sup>3</sup> = x<sup>2</sup> + 7, designed for speed, slightly less secure than *secp256r1*. 

**Message** 

The data we want to sign, in the context of the ODE this is an ASN.1-encoded IEEE1609.2 package that, if decoded, contains the public key used to sign the message and a sha256 digest of the message.

**Digest** 

This is a sha256 hash of the *message*, this is what is actually *signed* by the ECDSA routine.

**Proven Prime (P)** 

This is a large prime number chosen by a given standard. In *secp256k1* corresponding to the value 2<sup>256</sup> - 2<sup>32</sup> - 2<sup>9</sup> - 2<sup>8</sup> - 2<sup>7</sup> - 2<sup>4</sup> - 1. Equivalent to 0xfffffffffffffffffffffffffffffffffffffffffffffffffffffffefffffc2f or approximately 1.158 x 10<sup>77</sup>. All valid points on the *secp256k1* curve are less than this number, because to generate a point the X and Y values are the result of a modulo function by this number. In the case of *secp256r1*, this number is created through a guess-and-check process and _then included for reference for verifying public key<sup>Not sure if this is true?</sup>_

**Field Size (N)**

This represents how many valid points are possible in a given curve and proven prime. In the context of CV, this number is 

**Ephemeral point** 