# rsa_oracle (CyLab Academy)
**Category:** Crypto | **Technique:** Textbook RSA Multiplicative Homomorphism / Chosen-Ciphertext Attack

## Initial assessment
Got two files and a netcat oracle:
- `password.enc` - a big integer (RSA-encrypted password)
- `secret.enc` - starts with `Salted__`, so I know it's OpenSSL AES-encrypted with that password

The oracle lets you encrypt (`E`) and decrypt (`D`) whatever you want, except it refuses to decrypt `password.enc` directly.

## The idea
Since this is raw textbook RSA (no padding), multiplying two ciphertexts multiplies their plaintexts:

$$E(m_1) \times E(m_2) \equiv E(m_1 \times m_2) \pmod{n}$$

So if I encrypt a tiny decoy number $k$, multiply it with `password.enc`, and ask the oracle to decrypt that, it won't block it because it's a different number. Then I just divide the result by $k$ to get the password.

## How I solved it
Connected to the oracle and tried encrypting `2`:
```text
e
enter text to encrypt: 2
encoded cleartext as Hex m: 32
ciphertext (m ^ e mod n) <c_50>
```
Small issue: it treated `2` as ASCII, so it actually encrypted `0x32` (which is 50 in decimal), not `2`. Still works fine, I just have to account for it and divide by `50` at the end instead.

Multiplied `password.enc` by that output in Python:
```python
c = <contents of password.enc>
c_50 = <oracle output for '2'>
print(c * c_50)
```

Sent the output of that to the oracle with `d` to decrypt it. It gave back $m \times 50$ in hex (no need to worry about $\pmod{n}$ since $m \times 50$ is still way smaller than $n$).

Divided by `50` and converted back to ASCII:
```python
m_prime = 0x<hex output from oracle>
pw = m_prime // 50
print(bytes.fromhex(hex(pw)[2:]).decode())
```

Finally, after all that roundabout math, decrypted `secret.enc` with OpenSSL using that password:
```bash
openssl enc -aes-256-cbc -d -in secret.enc -out secret.txt -pass pass:<PASSWORD>
cat secret.txt
```

*Additional note: If OpenSSL complains about key derivation, add `-pbkdf2` or `-md sha256`.*

## Takeaway
This works because textbook raw RSA is malleable and deterministic. In real systems, you prevent chosen-ciphertext attacks like this by using proper padding schemes such as **RSA-OAEP** (and also obviously not exposing a raw decryption oracle).
