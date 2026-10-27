---
title: "Hashing, Encryption, and Encoding: What's the Difference?"
description: >-
  Passwords and provider API keys are both secrets, but storing them the same way can fail.
  What we need from them later explains where hashing, encryption, and encoding fit.
tags: [backend, security, python]
draft: false
author: mxpadidar
publishedAt: 2026-10-25
heroImage: ../assets/hero-images/hashing-vs-encryption-vs-encoding.png
---

A user's password and a payment provider's API key are both secrets stored by our backend.
But we need different things from them later. During login, we need to check a password someone
supplies. When calling the payment provider, we need the original key to send.

That difference determines how we store each one.

## What Do We Need Back?

Suppose we encrypt both values. Encryption turns the original data into ciphertext, which we can
decrypt with the correct encryption key. This works for the provider key: our backend decrypts it,
then sends it to the provider to authenticate a request.

It would also let us recover every user's password. Login doesn't require that ability. The user
already supplies a candidate; we only need to check whether it matches.

A cryptographic hash gives us a value derived from the input, without a decryption operation to get
the input back. For passwords, we use a dedicated password-hashing algorithm such as
[Argon2id][passwords]. At registration, we store its output. At login, we hash the submitted
password using the stored salt and parameters, then check the result against the stored hash.

The salt is a random value generated when we first hash the password and stored alongside the hash.
It makes the stored results differ even when two users choose the same password.

If we applied that same approach to the provider key, we'd have a problem on our next request.
The provider expects the original key. We can't recover it from the hash, and sending the hash
won't authenticate us.

The choice follows from what the application needs to do later. Password verification needs a
match. Calling the provider needs the original value.

That also changes what happens if someone copies the database. Password hashes still allow an
attacker to guess passwords and test each guess. Argon2id makes those attempts expensive; it doesn't
make weak passwords impossible to guess. A fast general-purpose hash such as SHA-256 makes that
attack cheaper, which is why it isn't suitable for password storage.

SHA-256 does fit other jobs. A software publisher can provide a file's SHA-256 hash so we can
hash our download and compare the results. A mismatch tells us the bytes differ. This only helps
detect a malicious replacement if we trust the expected hash: someone who can replace both the
file and its published hash can make them match again.

For the encrypted provider key, protection depends on keeping the encryption key separately secured.
Someone who obtains both can decrypt it. Our application needs access to that key across restarts,
so [key storage][key-storage] is part of the design.

Backups have the same need for recovery. We encrypt a database backup so someone who obtains the
backup file can't read its contents without the key. During a restore, we decrypt it to recover
the records. Losing the encryption key would also prevent us from restoring that backup.

## An Unreadable Value Can Still Be Public

Now suppose we Base64-encode the provider key before storing it. The result no longer looks like
the original, and we can recover the original when needed:

```python
import base64

api_key = b"provider-secret"
stored_value = base64.b64encode(api_key)

print(stored_value.decode())
print(base64.b64decode(stored_value).decode())
```

Output:

```text
cHJvdmlkZXItc2VjcmV0
provider-secret
```

Anyone who reads `stored_value` can run the same decoding step. There's no secret required.

[Base64][base64] represents bytes using text characters. That helps when a format expects text,
such as a JSON field carrying binary data. Its rules are public, so it gives everyone who receives
the encoded value a way to recover the bytes.

For example, an API might accept a small image as Base64 inside a JSON string. The receiver decodes
it to get the image bytes back. Other encodings solve different representation problems: UTF-8
represents text as bytes, while percent-encoding lets a URL carry characters with special meanings.
In a query value, `tea%26coffee` represents `tea&coffee`, keeping the `&` inside the value
instead of treating it as a separator between query parameters. None of these transformations
hides the data.

Encryption also lets us recover data, but recovery requires a key. Base64 encoding alone would
expose the provider key to anyone who could read that database field.

## One Stored Value Can Use Both

We can encrypt the provider key and then Base64-encode the ciphertext to place it in a text field.
When we need the key again, we reverse those steps:

```text
Store:  provider key → encrypt → ciphertext → Base64 encode → text field
Use:    text field → Base64 decode → ciphertext → decrypt → provider key
```

Decoding the field only gives us ciphertext. We still need the encryption key to recover the
provider key. Encoding hasn't added secrecy; it has made the encrypted bytes fit the storage format.
Some encryption libraries already do this: [Fernet][fernet] returns a URL-safe Base64-encoded token,
so there's no need to add that encoding step yourself.

[passwords]: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
[key-storage]: https://cheatsheetseries.owasp.org/cheatsheets/Key_Management_Cheat_Sheet.html
[base64]: https://docs.python.org/3/library/base64.html
[fernet]: https://cryptography.io/en/latest/fernet/
