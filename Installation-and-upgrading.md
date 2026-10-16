# Installation and upgrading

For administrators.

## Requirements

- Dolibarr 19 or later
- PHP 8.1 or later, with `curl`, `openssl`, `mbstring`, `dom` and `PDO`
- MySQL, MariaDB or PostgreSQL, the database Dolibarr already uses

## Install

1. Download `module_cyphtwebmail-x.y.z.zip` from the [releases page](https://github.com/cypht-org/dolibarr-cyphtWebmail/releases).
2. In Dolibarr, go to **Home** > **Setup** > **Modules/Applications** and open the **Deploy/install external app/module** tab.
3. Click **Choose File**, pick the zip, then click **Upload**.

![Uploading the module zip](images/deploy-module.png)

If Dolibarr can't write to its `custom` folder, unzip the file there yourself instead:

```bash
unzip module_cyphtwebmail-x.y.z.zip -d <dolibarr>/htdocs/custom/
```

The zip already contains the built webmail, there is nothing to build.

## Enable

1. Go back to the **Available app/modules** tab and type `cypht` in the filter.
2. Switch **CyphtWebmail** on.
3. Click the gear to open the module setup, see [Configuration](Configuration).

![CyphtWebmail in the module list](images/modules-page.png)

Every user now has **CyphtWeb** in the top menu. Each user adds their own mail account the first time, see [Getting started](Getting-started).

To let users see the sender's records next to their messages, give them the module's permissions on the user or group **Permissions** tab, see [Sender context](Sender-context#permissions).

## Upgrade

1. Download the new zip and install it the same way. If you unzip it by hand, replace the whole `custom/cyphtwebmail` folder.
2. In **Modules/Applications**, switch **CyphtWebmail** off and on again.

Switching it off and on lets Dolibarr pick up new menus, buttons, permissions and tables. Your settings, users' mail accounts and permissions are kept.

## Install from git

For developers, or to run the latest code. The webmail has to be built after cloning:

```bash
git clone https://github.com/cypht-org/dolibarr-cyphtWebmail.git <dolibarr>/htdocs/custom/cyphtwebmail
cd <dolibarr>/htdocs/custom/cyphtwebmail
php scripts/build.php
```

The build needs the PHP command line, Composer, and `proc_open()` and `exec()` enabled. You can also build from the module setup page with **Generate**, when Dolibarr isn't in production mode. See [CONTRIBUTING.md](https://github.com/cypht-org/dolibarr-cyphtWebmail/blob/master/CONTRIBUTING.md) for the rest.

---

<table align="left"><tr><td><a href="Sender-context">← Sender context</a></td></tr></table>
<table align="right"><tr><td><a href="Configuration">Configuration →</a></td></tr></table>
<table align="center"><tr><td><a href="Home">Home</a></td></tr></table>
<br clear="all">
