# Sender context

When you open a message, the webmail looks up the sender in Dolibarr and shows what you have with them, right on the **From** line.

![The sender's Dolibarr record next to the From line](images/sender-context.png)

## What you see

When the sender is in Dolibarr, you get:

- the company behind the contact, or what the company is to you (customer, prospect, supplier). Click it to open the record in Dolibarr.
- one chip for each kind of thing still open with them, for example:

```
From   Jane Doe <jane@acme.com>   │  Acme Corp ↗  Customer   2 Proposals €12,000   3 Unpaid invoices €4,200
```

Click a chip to list the latest records under it, each one links to its page in Dolibarr.

The chips count:

| Chip | What's counted |
|---|---|
| **Proposals** | validated proposals not yet signed or refused |
| **Orders** | validated or in progress orders |
| **Unpaid invoices** | validated invoices not paid yet |
| **Tickets** | tickets not closed |
| **Projects** | open projects |

Drafts are never counted. You only see the kinds your Dolibarr rights let you open, and your administrator can choose which ones are shown.

When nothing is open, you see **Nothing open**.

## A sender who isn't in Dolibarr

Click **Add sender as prospect**. A new prospect is created with the name from the message, and the webmail gives you a link to it.

## If the lookup fails

Click **Check records** to try again.

## Permissions

Your administrator gives these in Dolibarr, on the user or group **Permissions** tab:

- **See the sender's records in the webmail**: shows the panel.
- **Create a prospect from a message sender**: shows **Add sender as prospect**.

Both also need the matching Dolibarr rights on third parties, so nobody sees a record they couldn't already open in Dolibarr.
