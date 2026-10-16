# Sender context

When you open a message, the webmail looks up the sender in Dolibarr and shows what you have with them, right on the **From** line.

![An opened message, with the sender's Dolibarr record on the From line](images/opened-message.png)

## What you see

![The From line, close up](images/sender-context.png)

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

The sender is looked up by email address, not by name. Messages sent through a shared address, like a mailing list, all show the record that has that address.

## Add a sender as a prospect

When nobody in Dolibarr has the sender's address, the From line shows **Add sender as prospect** instead.

![A sender who isn't in Dolibarr yet](images/prospect-1-button.png)

1. Click **Add sender as prospect**.
2. Check the **Name**. It's filled in with the sender's name, you can type the company name instead. Click **Create prospect**.

   ![Naming the new prospect](images/prospect-2-dialog.png)

3. The prospect is created. Click **Open the record** to see it in Dolibarr, or **Close** to go back to the message.

   ![The prospect is created](images/prospect-3-created.png)

The From line shows the new prospect straight away:

![The same message after adding the sender](images/prospect-4-after.png)

In Dolibarr, it's a new third party with the sender's email address, marked as a prospect. You can turn it into a customer later.

![The new prospect in Dolibarr](images/prospect-5-record.png)

## If the lookup fails

Click **Check records** to try again.

## Permissions

Your administrator gives these in Dolibarr, on the user or group **Permissions** tab:

- **See the sender's records in the webmail**: shows the panel.
- **Create a prospect from a message sender**: shows **Add sender as prospect**.

Both also need the matching Dolibarr rights on third parties, so nobody sees a record they couldn't already open in Dolibarr.

---

<table align="left"><tr><td><a href="Home-page-box">← Home page box</a></td></tr></table>
<table align="right"><tr><td><a href="Installation-and-upgrading">Installation and upgrading →</a></td></tr></table>
<table align="center"><tr><td><a href="Home">Home</a></td></tr></table>
<br clear="all">
