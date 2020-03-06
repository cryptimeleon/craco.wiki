# Implementing Elgamal Encryption
In this document, we show to to use the **upb.crypto.math** library to implement an example scheme, the Elgamal encryption scheme [1].

First, lets review how it works:

Let G be a cyclic group of order q.

**KeyGen**: 

1. Choose integer a from {0, 1, ..., q-1} uniformly at random.
2. Choose generator g of G uniformly at random.
3. The secret key is sk = (G, g, a, h=g<sup>a</sup>) and the public key is pk = (G, g, h)

**Encryption(pk, m)**: 

1. Choose r from {0, 1, ..., q-1} uniformly at random.
2. The ciphertext is c = (c<sub>1</sub>, c<sub>2</sub>) = (g<sup>r</sup>, m &middot; h<sup>r</sup>).

**Decryption(sk, c=(c<sub>1</sub>, c<sub>2</sub>))**:

1. The message is m = c<sub>2</sub> &middot; c<sub>1</sub><sup>-a</sup>.

## Creating classes

To represent the different parts of the scheme, we start off by creating some classes.

The `ElgamalEncryptionScheme` class houses the different algorithms that are part of the scheme such as encryption and key generation. Let's have it implement the existing `AsymmetricEncryptionScheme` interface contained in the **upb.crypto.craco** library:

```java
public class ElgamalEncryptionScheme implements AsymmetricEncryptionScheme {
}
```

This interface – together with `EncryptionScheme` – contains the methods required for an asymmetric encryption scheme already: `generateKeyPair()`, `encrypt()` and `decrypt()`, as well as some methods for working with representations, more on those later.

Next, lets create classses for the secret and public key, `ElgamalSecretKey` and `ElgamalPublicKey`, implementing the `DecryptionKey` and `EncryptionKey` interfaces included in **upb.crypto.craco**, respectively.

```java
// ElgamalSecretKey.java
public class ElgamalSecretKey implements DecryptionKey {
}

// ElgamalPublicKey.java
public class ElgamalPublicKey implements EncryptionKey {
}
```

Lastly, some classes for the ciphertext and plaintext/message:

```java
// ElgamalPlainText.java
public class ElgamalPlainText implements PlainText {
}

// ElgamalCipherText.java
public class ElgamalCipherText implements CipherText {
}
```


[1] T. Elgamal, "A public key cryptosystem and a signature scheme based on discrete logarithms," in *IEEE Transactions on Information Theory*, vol. 31, no. 4, pp. 469-472, July 1985.