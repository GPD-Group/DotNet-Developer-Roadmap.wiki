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

* **Asymmetric Algorithm** - _"Asymmetric cryptographic algorithms, also known as public-key algorithms, require that both sender and receiver maintain a pair of related keys: a private key and a public key. Both keys are unique to the entity. The public key can be made available to anyone; this key is used for encoding data that is sent to a receiver. The private key must be kept private by the receiver; this key is used for decoding messages encoded using the receiver's public key. The [RSACryptoServiceProvider](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.rsacryptoserviceprovider?view=net-8.0) class is an implementation of a public-key algorithm. For an in-depth discussion of public-key encryption and algorithms, see the "Public-Key Encryption" section in [Cryptographic Services](https://learn.microsoft.com/en-us/dotnet/standard/security/cryptographic-services). For information about how to use the Strong Name tool (Sn.exe) to create key pairs, see [How to: Create a Public-Private Key Pair](https://learn.microsoft.com/en-us/dotnet/standard/assembly/create-public-private-key-pair). You can use public-key systems to form digital signatures. Digital signatures are used to help to protect the integrity of data. For example, to use a public-key system to digitally sign a message, the sender first applies a hash function to the message to create a message digest. The sender then encrypts the message digest with the sender's private key to create the sender's personal signature. Upon receiving the message and signature, the receiver decrypts the signature using the sender's public key to recover the message digest and hashes the message using the same hash algorithm that the sender used. If the message digest that the receiver computes matches the message digest received from the sender, the receiver can assume that the message was not altered while in transit. Note that anyone can verify a signature, because the sender's public key is common knowledge. This technique does not retain the secrecy of the message; for the message to be secret, it must also be encrypted. The .NET Framework provides the following classes that implement digital signature algorithms: [DSACryptoServiceProvider](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.dsacryptoserviceprovider?view=net-8.0), [RSACryptoServiceProvider](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.rsacryptoserviceprovider?view=net-8.0), [ECDsa](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.ecdsa?view=net-8.0) (base class), and [ECDsaCng](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.ecdsacng?view=net-8.0). The [System.Security.Cryptography](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography?view=net-8.0) namespace provides concrete classes for [RSA](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.rsa?view=net-8.0) and [DSA](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.dsa?view=net-8.0) only."_ [Reference](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.asymmetricalgorithm?view=net-8.0)

**Example Code (Contained within the repo: Cryptography of libraries)**:

**Symmetric Encryption (AES)**

```
public class AESHelper : IAESHelper
{
    public byte[] EncryptToBytes(string text, byte[] key, byte[] iv)
    {
        try
        {
            using (var aes = Aes.Create())
            {
                aes.Key = key;
                aes.IV = iv;
                using (MemoryStream memoryStream = new MemoryStream())
                {
                    using (CryptoStream cryptoStream = new CryptoStream(
                    memoryStream, aes.CreateEncryptor(key, iv), CryptoStreamMode.Write))
                    {
                        using (StreamWriter swEncrypt = new StreamWriter(cryptoStream))
                        {
                            //Write all data to the stream.
                            swEncrypt.Write(text);
                        }
                        
                        return memoryStream.ToArray();
                    }
                }
            }
        }
        catch (Exception ex)
        {
            return null;
        }
    }
    public string EncryptToBase64String(string text, byte[] key, byte[] iv)
    {
        return Convert.ToBase64String(EncryptToBytes(text, key, iv));
    }

    public string DecryptFromBase64String(string cyphertext, byte[] key, byte[] iv)
    {
        try
        {
            using (var aes2 = Aes.Create())
            {
                var bytes = Convert.FromBase64String(cyphertext);
                using (MemoryStream ms = new MemoryStream(bytes))
                {
                    using (var cs = new CryptoStream(ms, aes2.CreateDecryptor(key, iv), 
                        CryptoStreamMode.Read))
                    {
                        using (StreamReader srDecrypt = new StreamReader(cs))
                        {

                            // Read the decrypted bytes from the decrypting stream
                            // and place them in a string.
                            return srDecrypt.ReadToEnd();
                        }
                    }
                }
            }
        }
        catch (Exception ex) 
        {
            return null;
        }
    }        

    public (byte[] key, byte[] iv) GenerateKeyAndIV()
    {
        using(var aes = Aes.Create()) 
        {
            aes.GenerateKey();
            aes.GenerateIV();
            return (aes.Key, aes.IV);
        }
    }

    public (byte[] key, byte[] iv) GenerateKeyAndIV(
        PaddingMode padding = PaddingMode.PKCS7, 
        int keysize = 256,
        int blocksize = 128,
        CipherMode ciphermode = CipherMode.CBC)
    {
        using (var aes = Aes.Create())
        {
            aes.Padding = padding;
            aes.KeySize = keysize;
            aes.BlockSize = blocksize;
            aes.Mode = ciphermode;
            aes.GenerateKey();
            aes.GenerateIV();
            return (aes.Key, aes.IV);
        }
    }
}
```

**Asymetric Encryption (RSA)**

```
public class RSAHelper : IRSAHelper
{
    public byte[] DecryptData(byte[] data, string privatekey)
    {
        using (var asymmetricProvider = new RSACryptoServiceProvider())
        {
            asymmetricProvider.FromXmlString(privatekey);
            if (asymmetricProvider.PublicOnly)
                throw new Exception("The key provided is a public key and does not contain the private key elements required for decryption");
            return asymmetricProvider.Decrypt(data, true);
        }
    }

    public string DecryptStringFromBase64(string value, string privatekey)
    {
        return Encoding.UTF8.GetString(EncryptData(Convert.FromBase64String(value), privatekey));
    }

    public byte[] EncryptData(byte[] data, string publickey)
    {
        using (var asymmetricProvider = new RSACryptoServiceProvider())
        {
            asymmetricProvider.FromXmlString(publickey);
            return asymmetricProvider.Encrypt(data, true);
        }
    }

    public string EncryptStringToBase64(string value, string publickey)
    {
        return Convert.ToBase64String(EncryptData(Encoding.UTF8.GetBytes(value), publickey));
    }

    public (string publickey, string privatekey) GenerateNewKeyPair(RSAKeySizes keysize = RSAKeySizes.VeryHighStrength)
    {
        using(var rsa = new RSACryptoServiceProvider((int)keysize))
        {
            return (publickey: rsa.ToXmlString(false), privatekey: rsa.ToXmlString(true));
        }
    }
}
```

