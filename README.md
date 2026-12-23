# smtp-on-socket

Two small Python scripts that speak the SMTP protocol directly over a TCP socket — one plaintext, one over SSL/TLS — to show how email is actually sent at the wire level, and why plain SMTP cannot verify who a message really comes from.

This is an educational demonstration of a well-known property of SMTP, intended for learning and for authorized testing of servers you own or are permitted to test.

## Why this exists

The base SMTP protocol has no built-in authentication of the sender. A client simply states a `MAIL FROM` address, and a server that does not require authentication will accept it as-is. Nothing in the protocol forces that address to match the real sender, so the header the recipient sees can be forged.

This is the reason modern email relies on layers added *on top* of SMTP — SMTP AUTH, plus SPF, DKIM, and DMARC — to establish and verify sender identity. These scripts help you see the underlying gap those mechanisms were built to close.

![The sender-identity gap in plain SMTP](docs/identity-gap.svg)

## What the scripts do

Both scripts open a raw socket to a mail server and walk through the SMTP conversation by hand:

1. Connect to the server and read its greeting.
2. Send `HELO`.
3. Send `MAIL FROM:` and `RCPT TO:`.
4. Send the `DATA` section (subject, from/to headers, body), terminated by a line containing a single `.`.

- **`send_smtp.py`** — plaintext SMTP (typically port 25 or 587).
- **`send_smtp_ssl.py`** — the same flow wrapped in an SSL/TLS socket (typically port 465).

Each step prints both the client command and the server's response, so you can watch the exchange as it happens.

![SMTP conversation sequence](docs/smtp-sequence.svg)

> These scripts only work against a server that does **not** require authentication. A correctly configured server will reject the conversation.

## Usage

Edit the configuration variables at the top of the script for your server and addresses:

```python
HOST, PORT      = "mail.domain1.com", 587
sender_email    = "user1@domain1.com"
receiver_email  = "user2@domain1.com"
```

Then run it:

```bash
python3 send_smtp.py        # plaintext
python3 send_smtp_ssl.py    # SSL/TLS
```

Requires Python 3 (standard library only — no dependencies).

## Scope and responsible use

Only run these against mail servers you own or have explicit, written permission to test. Sending forged or deceptive email to systems you do not control is unauthorized access and is illegal in most jurisdictions. The author provides this for education and legitimate testing and is not responsible for misuse.

---

*Created by Zia Nazari, April 2022 — nazari.zia@gmail.com*
