# Paralax.Security

[![NuGet Version](https://img.shields.io/nuget/v/Paralax.Security.svg?style=flat&logo=nuget)](https://www.nuget.org/packages/Paralax.Security/)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/itsharppro/Paralax/blob/HEAD/LICENSE)

**Paralax.Security** provides encryption, hashing and signing for services built with the **Paralax Framework**.

Part of the [Paralax Framework](https://github.com/itsharppro/Paralax), founded, developed and maintained by the **[IT#Pro Software Development](https://itsharppro.com)** team.

---

## Installation

The package is available on NuGet: [Paralax.Security](https://www.nuget.org/packages/Paralax.Security/).

```bash
dotnet add package Paralax
dotnet add package Paralax.Security
```

---

## Registration

```csharp
builder.Services
    .AddParalax(configuration: builder.Configuration)
    .AddSecurity()
    .Build();
```

`AddSecurity()` registers three singletons: `IEncryptor`, `IHasher` and `ISigner`.

---

## IEncryptor: AES encryption

```csharp
string cipher = encryptor.Encrypt("secret data", key);
string plain  = encryptor.Decrypt(cipher, key);

byte[] cipherBytes = encryptor.Encrypt(data, iv, key);   // explicit 16-byte IV and key
byte[] plainBytes  = encryptor.Decrypt(cipherBytes, iv, key);
```

- AES with a 256-bit key. A string key is converted to 32 bytes: longer keys are cut, shorter ones are padded with zeros, so use a random 32-byte key.
- The string variant generates a random IV and puts it, Base64-encoded, in front of the cipher text.

## IHasher: hashing

| Method | Algorithm |
|---|---|
| `Hash(string)`, `Hash(byte[])` | SHA-256 |
| `HashWithSHA3(string)` | SHA3-256 |
| `HashWithBcrypt(string, workFactor = 12)` | BCrypt |
| `HashWithPBKDF2(string, salt, iterations = 10000, keyLength = 32)` | PBKDF2 with SHA-256 |
| `HashWithArgon2(string, salt, memorySize = 65536, iterations = 3, parallelism = 1)` | Argon2i |

For passwords use BCrypt or Argon2, not plain SHA-256.

## ISigner: X.509 signatures

```csharp
string signature = signer.Sign(payload, certificate);              // certificate with an RSA private key
bool valid = signer.Verify(payload, certificate, signature);       // certificate with the RSA public key

byte[] sig = signer.Sign(bytes, certificate);
bool ok    = signer.Verify(bytes, certificate, sig, throwException: true);
```

RSA, SHA-256 and PKCS#1 v1.5 padding.

---

## Support and Contact

Paralax is developed and maintained by the **IT#Pro Software Development** team ([itsharppro.com](https://itsharppro.com)), led by **Andrii Voznesenskyi ([SaintAngeLs](https://github.com/SaintAngeLs))**.

Please send all inquiries and requests to **[info@itsharppro.com](mailto:info@itsharppro.com)** or **[voznesenskijandrej5@gmail.com](mailto:voznesenskijandrej5@gmail.com)** (Andrii Voznesenskyi).

- All Paralax packages on NuGet: [nuget.org/profiles/itsharppro](https://www.nuget.org/profiles/itsharppro)
- Issues: [github.com/itsharppro/Paralax/issues](https://github.com/itsharppro/Paralax/issues)
- GitHub: [itsharppro](https://github.com/itsharppro) (IT#Pro), [DevITSharpPRO](https://github.com/DevITSharpPRO), [SaintAngeLs](https://github.com/SaintAngeLs) (Andrii Voznesenskyi)

## License

Apache-2.0. See [LICENSE](https://github.com/itsharppro/Paralax/blob/HEAD/LICENSE).
