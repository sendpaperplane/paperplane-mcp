---
name: send-real-mail
description: Draft, price and mail a real paper letter or certified mail through USPS with paperplane. Use when someone wants to send physical mail, such as a demand letter, a notice to a landlord or tenant, a cancellation, a dispute or a personal letter, or asks what mailing a letter costs or whether one arrived.
---

# Send real mail

A mailed letter costs money and can't be recalled once it prints. Get the letter, the addresses and the price right first, and let the person decide.

## 1. Gather what's needed

- The recipient's name and full US mailing address.
- The sender's name and return address. Undeliverable mail goes back there.
- What the letter should say, or a link to a finished PDF.

Ask for anything missing. Never guess an address.

## 2. Choose a mail class

| The person needs | `mail_class` |
| - | - |
| An ordinary letter | `first_class` |
| Proof of mailing and tracking, as many legal notices call for | `certified` |
| The same, plus a signed delivery record | `certified_err` |
| The fastest option | `priority` |

If a law, lease or contract says how notice must be given, follow its wording. When it isn't clear, say so and suggest the person check. Don't give legal advice.

## 3. Draft and show the letter

Write the full letter, then show all of it. Look for leftover placeholders such as `[Name]`, wrong dates and wrong amounts. A letter can be up to 12 pages.

## 4. Get a quote

Call `quote_letter` with the mail class, page count, both addresses and the text. It's free and changes nothing.

- If `address_warnings` comes back, show the person each warning and settle it before going on.
- Tell them the total and the terms link that comes with the quote.
- The confirmation token works once, for 30 minutes, for exactly what was quoted. After any change, quote again.

## 5. Send after a clear yes

Once the person has seen the letter, the addresses and the total, and said yes, call `send_letter` with the same details and the token. Give them the payment link it returns. Nothing prints until they pay on that page, so don't say the letter is sent before then.

To rehearse, set `sandbox: true`. Nothing is mailed or charged. Say clearly that it was a rehearsal.

## 6. Follow up

Keep the order ID in the conversation. `get_letter_status` shows where the order stands. A first-class letter has no tracking number, so don't promise a delivery date for one.
