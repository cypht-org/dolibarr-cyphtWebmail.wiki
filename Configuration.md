# Configuration

For administrators.

## Open the setup page

1. Click **CyphtWeb** in the top menu.
2. Click **Module setup** at the bottom of the left menu.

![Opening the module setup](images/open-setup.png)

You can also open it with the gear next to **CyphtWebmail** in the module list, see [Installation and upgrading](Installation-and-upgrading#enable). **Module setup** is only shown to administrators.

Change what you need and click **Save** at the bottom. Users get the change the next time they open the webmail, there is nothing to rebuild.

## Address book

![Address book and sender records settings](images/setup-settings-1.png)

| Setting | Default | What it does |
|---|---|---|
| **List staff accounts** | on | Adds your Dolibarr users to the webmail address book, so colleagues can find each other. |
| **Maximum contacts loaded** | 2000 | How many contacts the webmail loads. Raise it only if you have more. |

## Sender records

What the [sender context](Sender-context) shows next to a message.

| Setting | Default | What it does |
|---|---|---|
| **Record types shown** | all | Proposals, orders, invoices, tickets and projects. Types whose module is off, or that the user can't read, stay hidden anyway. |
| **Invoices shown** | Unpaid only | **Unpaid only** shows what they owe you, **All validated** everything you billed them. |
| **Records listed per type** | 3 | How many records are listed when a chip is opened, between 1 and 10. |

## Interface

![Interface and home page settings](images/setup-settings-2.png)

| Setting | Default | What it does |
|---|---|---|
| **Language** | Same as their account | Uses each user's Dolibarr language in the webmail. **Chosen in the webmail** lets them pick in the webmail settings. |
| **Light or dark** | Match the page around it | Follows Dolibarr's dark mode, so the webmail never looks out of place. **Chosen in the webmail** lets users pick a theme. |
| **Message format** | HTML (rich text editor) | Gives everyone the HTML editor, see [Writing messages](Writing-messages). **Chosen in the webmail** lets each user pick plain text, HTML or Markdown. |

The **Same as their account**, **Match the page around it** and **HTML** choices are applied each time a user opens the webmail, so a different choice made inside the webmail won't stick.

## Home page

| Setting | Default | What it does |
|---|---|---|
| **Webmail box** | on | Shows the [Webmail box](Home-page-box) on the Dolibarr home page. |
| **Late after** | 2 days | Unread messages from contacts older than this are counted as late. 0 turns it off. |

## Build tab

The **Build** tab shows which Cypht version is installed and built, and whether the build is up to date.

![The Build tab](images/setup-build.png)

Release zips are already built, so you don't need **Generate / Rebuild Cypht configuration** unless you change files under `cypht/modules/`, see [Installation and upgrading](Installation-and-upgrading#install-from-git).

## Other settings

A few advanced settings, like session lifetime or the address Dolibarr uses to call itself, have no field on this page. They are set in **Home** > **Setup** > **Other**, the full list is in the [README](https://github.com/cypht-org/dolibarr-cyphtWebmail#configuration-reference).

---

<table align="left"><tr><td><a href="Installation-and-upgrading">← Installation and upgrading</a></td></tr></table>
<table align="right"><tr><td><a href="Troubleshooting">Troubleshooting →</a></td></tr></table>
<table align="center"><tr><td><a href="Home">Home</a></td></tr></table>
<br clear="all">
