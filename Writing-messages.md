# Writing messages

## Open a new message

Click **Compose** in the webmail menu.

![The compose page](images/compose.png)

To write to someone from a Dolibarr record instead, use the [New message button](New-message-button) on their card.

## Add recipients

Start typing a name or an address in **To**. Your Dolibarr third parties, contacts and users come up as suggestions, click one to add it.

![Suggestions from Dolibarr contacts](images/autocomplete.png)

The **+** at the end of the field adds **Cc** and **Bcc**.

## Write the message

The editor works like a word processor: headings, bold, colors, lists, tables, links. The message is sent as HTML, with a plain text copy for mail apps that don't show HTML.

If your administrator lets each user choose, you can switch to plain text in **Settings** > **Site** > **General** > **Outbound mail format**. On a phone, the webmail always uses plain text.

## Use an email template

Your Dolibarr email templates are available on the compose page.

1. Click **Use a template**.
2. Pick a template in the list. Type in **Search templates** to find one quickly.
3. Check the **Preview** and click **Insert**.

![Picking a template](images/template-picker.png)

The template fills **Subject** if it's still empty, and goes in the message where your cursor is, so your signature stays in place. Changed your mind? Click **Undo** under the editor.

Some templates are made for a specific Dolibarr record, like a member or a ticket. The preview warns you when a template has placeholders such as `__MEMBER_FULLNAME__` that you need to replace by hand.

Templates are managed in Dolibarr, under **Email templates** in the left menu (administrators only).

## Send

Click **Send**.

![A message ready to send](images/compose-ready.png)

The arrow next to **Send** has **Send & Archive**, which also moves the message you are replying to into your archive folder.

The other buttons:

- **Sign**: add the signature from your profile at the end of the message.
- **Attach**: add files.
- **Save**: keep the message in **Drafts** to finish later.
- **Reset**: clear the form and start over.

A copy of what you send goes to **Sent** when your account has a profile, see [Getting started](Getting-started).

---

<table align="left"><tr><td><a href="Getting-started">← Getting started</a></td></tr></table>
<table align="right"><tr><td><a href="New-message-button">New message button →</a></td></tr></table>
<table align="center"><tr><td><a href="Home">Home</a></td></tr></table>
<br clear="all">
