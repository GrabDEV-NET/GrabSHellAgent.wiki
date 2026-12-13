<sub>🇬🇧 English · [🇩🇪 Deutsch](SSH-Schlüssel-erzeugen)</sub>

<img src="images/icon-keygen.webp" width="56" align="right" alt="">

![GrabKEYgen](images/en/keygen.webp)

## What GrabKEYgen is

A small program that creates SSH keys and converts them between the OpenSSH and PuTTY formats. Everything happens on your computer; nothing is transmitted. It's included in GrabSHell and also available as a single file `GrabKEYgen-<Version>-portable.exe` with no installation, for a USB drive too. Free of charge, for personal and business use.

## Create a key

1. Choose the **Key type**: Ed25519, RSA 4096, RSA 3072 or ECDSA P-256, P-384, P-521. Ed25519 is short, fast and secure, and the best choice for almost all servers. RSA is there for older systems.
2. Enter a **Comment**, for example `name@laptop`. It helps you recognize the key later.
3. Click **Generate** and move the mouse in the area, or click **Skip**.
4. Set a **Key passphrase** and repeat it.
5. Save the private key with **Save (OpenSSH) …** or **Save (.ppk) …**.

## Randomness from mouse movements

The keys use Windows' secure random numbers, which is entirely sufficient. Your mouse movements are added on top: They are mixed and combined with the Windows random numbers. So they can only increase security, never reduce it.

## Passphrase

Without a passphrase, anyone who gets the file can use the key. That's why GrabKEYgen asks if you don't set one. With [GrabSHellAgent](Manage-keys), you still only have to enter it rarely.

## Add it to the server

Copy the **Public key** with **Copy** and paste it into `~/.ssh/authorized_keys` on the server. The **Fingerprint** helps you compare.

---
<sub>This page in 24 languages, together with GrabSHell, at [docs.grabdev.net](https://docs.grabdev.net/en/keygen/index.html).</sub>
