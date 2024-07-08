**What is it?**

  **Cryptography** - _"Cryptography is a technique of securing communication by converting plain text into ciphertext. It involves various algorithms and protocols to ensure data confidentiality, integrity, authentication, and non-repudiation."_ [Reference](https://www.geeksforgeeks.org/cryptography-and-its-types/)

**Types of Cryptography**

 **1. Symmetric Key Cryptography**

 **2. Hash Functions**

 **3. Asymmetric Key Cryptography**

**How .Net Structures Cryptography Classes**

* The above types have a base abstract class and all reside in the namespace, **System.Security.Cryptography**
* Each of the above types have different algorithms available inside the namespace, **System.Security.Cryptography**

**SymmetricAlgorithm** - base abstract class

**Types of Algorithms**:
* Aes
* DES **(Unsafe)**
* RC2 **(Unsafe)**
* TripleDES

**AsymmetricAlgorithm** - base abstract class

**Types of Algorithms**:
* DSA
* ECAlgorithm
* RSA

**HashAlgorithm** - base abstract class

**Types of Algorithms**:
* KeyedHashAlgorithm
* MD5 **(Unsafe)**
* RIPEMD160
* SHA1 **(Unsafe)**
* SHA256
* SHA3_256
* SHA3_384
* SHA3_512
* SHA384
* SHA512

**Cryptography Algorithms to Avoid due to insecurity**:
* MD5 - subject to hash collision attacks, options to use instead: hashes from the SHA-2 family **(SHA512, SHA384, SHA256)**.
* SHA1 - subject to collision problems, optiosn to use instead: hashes from the SHA-2 family **(SHA512, SHA384, SHA256)**.
* DES - contains a small key size, which could be brute-forced in less than a day, option to use instead: **Aes**.
* RC2 - is susceptible to a related-key attack, where the attacker finds mathematical relationships between all key values, option to use instead: **Aes**.
* [Reference](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca5351)

**Overview of different Algorithms**:
* **Hash Algorithm** - _"map binary strings of an arbitrary length to small binary strings of a fixed length, known as hash values. A cryptographic hash function has the property that it is computationally infeasible to find two distinct inputs that hash to the same value. Hash functions are commonly used with digital signatures and for data integrity."_ [Reference](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.hashalgorithm?view=net-8.0)

* **Symmetric Algorithm** - _"use a chaining mode called cipher block chaining (CBC), which requires a key ([Key](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.symmetricalgorithm.key?view=net-8.0)) and an initialization vector ([IV](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.symmetricalgorithm.iv?view=net-8.0)) to perform cryptographic transformations on data. To decrypt data that was encrypted using one of the [SymmetricAlgorithm](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.symmetricalgorithm?view=net-8.0) classes, you must set the [Key](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.symmetricalgorithm.key?view=net-8.0) property and the [IV](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.symmetricalgorithm.iv?view=net-8.0) property to the same values that were used for encryption. For a symmetric algorithm to be useful, the secret key must be known only to the sender and the receiver.
Note that when using derived classes, it is not enough, from a security perspective, to simply force a garbage collection after you have finished using the object. You must explicitly call the [Clear](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.symmetricalgorithm.clear?view=net-8.0) method on the object to zero out any sensitive data within the object before it is released. Note that garbage collection does not zero out the contents of collected objects but simply marks the memory as available for reallocation. Thus the data contained within a garbage collected object may still be present in the memory heap in unallocated memory. In the case of cryptographic objects, this data could contain sensitive information such as key data or a block of plain text. All cryptographic classes in the .NET Framework that hold sensitive data implement a Clear method. When called, the Clear method overwrites all sensitive data within the object with zeros and then releases the object so that it can be safely garbage collected. When the object has been zeroed and released, you should then call the Dispose method with the disposing parameter set to True to dispose of all managed and unmanaged resources associated with the object."_ [Reference](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.symmetricalgorithm?view=net-8.0)



