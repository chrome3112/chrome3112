These are the private keys reversed from the `widevinecdm` 4.10.3112 binaries for all available platforms: Windows (ARM64, x64, and x86), Mac (ARM64 and x64), and Linux (ARM64 and x64). Client ID blobs are also included, VMP is left up-to you.

Do note that ChromeCDM now uses two seperate keys for signing and decryption, so use `sign_key.pem` with RSA-PSS-SHA1 for signing requests and `decrypt_key.pem` with RSA-OAEP-SHA1 for decrypting session keys. For use with existing code like pywidevine you must adjust the session key unwrapping code to use the decrypt key instead of the main private key.

Additionally, if you want to decrypt and intercept request and license pairs from a real browser (i.e. widevine-l3-decryptor style), ChromeCDM now uses Protocol Version 2.2 which applies SHA512 to request message bytes before they're used in signing and key derivation, and your code will need to be adjusted to correctly verify requests and decrypt licenses:

#### Signing:
V2.1:
```
signature = RSA-PSS-SHA1(LicenseRequest.Msg.SerializeToString())
```
V2.2:
```
signature = RSA-PSS-SHA1(SHA512(LicenseRequest.Msg.SerializeToString()))
```

#### KDF:
V2.1:
```
enc_key     = AES-CMAC(session_key, 0x01 || "ENCRYPTION\0"     || LicenseRequest.Msg.SerializeToString() || 0x00000080)
auth_key[i] = AES-CMAC(session_key, 0x0i || "AUTHENTICATION\0" || LicenseRequest.Msg.SerializeToString() || 0x00000200)  # i = 1..4
```
V2.2:
```
enc_key     = AES-CMAC(session_key, 0x01 || "ENCRYPTION\0"     || SHA512(LicenseRequest.Msg.SerializeToString()) || 0x00000080)
auth_key[i] = AES-CMAC(session_key, 0x0i || "AUTHENTICATION\0" || SHA512(LicenseRequest.Msg.SerializeToString()) || 0x00000200)  # i = 1..4
```

----
#
If this has helped you in any way or saved you time, feel free to support the work:

XMR: `83Dnv4UjStFFnT8vMZStWQUYcjzaUoQg9G7ELBkcBAJRMwMaRsFdESFMCK3B4JmNngYx4DQTrgkGJfQHebKy23983eqqQ8K`

ETH: `0x258946f505db1bC99f832E856068EF731CD9a4C8`

BTC: `bc1quj90xzh22gr445t52k5enszdfy6ur6g40ay8kc`
