# MapBuilder – Pantheon WordPress Management and Update Guide

This is a technical document that explains the architecture of the Pantheon platform and provides step-by-step instructions for managing updates using the standard Dev-Test-Live workflow.

---

## 📋 Table of Contents
1. [Platform Overview & Core Architecture](#1-platform-overview--core-architecture)
2. [Sites in This Account](#2-sites-in-this-account)
3. [The Dev-Test-Live Workflow Overview](#3-the-dev-test-live-workflow-overview)
4. [Workflow: Routine Core and Plugin Updates (SFTP Mode)](#4-workflow-routine-core-and-plugin-updates-sftp-mode)
5. [Local Development (MAMP or Similar)](#5-local-development-mamp-or-similar)
6. [Adding Your SSH Key to Pantheon](#6-adding-your-ssh-key-to-pantheon)
7. [Adding a User to the Site Team](#7-adding-a-user-to-the-site-team)
8. [Best Practices & Troubleshooting](#8-best-practices--troubleshooting)

---

## 1. Platform Overview & Core Architecture

Pantheon is a premium, cloud-based WebOps and managed WordPress hosting platform built specifically for developers, agencies, and enterprise marketing teams.

Instead of using traditional virtual machines or shared hosting servers, Pantheon operates on a unique **container-based architecture** that isolates resources and scales automatically during sudden spikes in traffic.

### Core Platform Features

* **Dev-Test-Live Pipeline:** Built-in isolated environments allow you to safely develop and test changes before pushing them live.
* **Multidev Environments:** Separate feature branches can be spun up on-demand for team collaboration without breaking the master codebase.
* **SFTP Workflows:** Developers can use SFTP mode to edit files directly on the server.
* **Built-In Global CDN:** Native integration with Fastly ensures ultra-low response times around the world.
* **Autopilot Automation:** Routine tasks like WordPress core updates and visual regression testing can be handled automatically by the platform.

---

## 2. Sites in This Account

This Pantheon account currently hosts a **single site**.

| Property | Value |
| --- | --- |
| **Site name** | `mapbuilder` |
| **Site ID** | `257a1340-1290-46aa-8983-68b6740b2a55` |
| **Dashboard** | `https://dashboard.pantheon.io/sites/257a1340-1290-46aa-8983-68b6740b2a55` |
| **Environments** | Dev, Test, Live (standard Dev → Test → Live pipeline) |
| **CMS** | WordPress |
| **Theme stack** | Astra + Astra Pro Addon, with Beaver Builder (theme and page builder) and PowerPack add-ons |
| **Notable plugins** | Nginx Helper (cache), WP All Import / WP All Export, Font Awesome |

### Environment URLs

| Environment | Platform URL | Custom Domain |
| --- | --- | --- |
| **Dev** | https://dev-mapbuilder.pantheonsite.io/ | — |
| **Test** | https://test-mapbuilder.pantheonsite.io/ | — |
| **Live** | https://live-mapbuilder.pantheonsite.io/ | https://mapbuilder.wri.org/ |

### Connection Info

Each environment (Dev, Test, and Live) exposes a **Connection Info** button in its Pantheon Dashboard header. Opening it reveals the connection details and ready-to-copy links for:

* **Git** — the SSH clone/push URL for the environment's code repository.
* **Database** — host, port, username, password, and a direct MySQL connection command for the environment's database (used for syncing or inspecting data).
* **SFTP** — host, port, username, and an SFTP connection command for editing files directly on the server (used in the SFTP workflow, [Section 4](#4-workflow-routine-core-and-plugin-updates-sftp-mode)). When you connect over SFTP/FTPS, the WordPress codebase lives in the **`code/`** folder at the root of the connection (e.g., `code/wp-content/`, `code/wp-config.php`).

> **Note:** Connection credentials are environment-specific and tied to your Pantheon user account. Treat them as secrets — never commit them to the repository or share them outside the team.

### Platform Configuration (`pantheon.yml`)

The site's platform configuration lives in `pantheon.yml` at the repository root. It currently holds only the defaults (overrides to `pantheon.upstream.yml` would be added here):

```yaml
# Put overrides to your pantheon.upstream.yml file here.
# For more information, see: https://pantheon.io/docs/pantheon-yml/
api_version: 1
php_version: 8.3
```

| Line | Purpose |
| --- | --- |
| `# Put overrides ...` | Comment — reminder that this file overrides the upstream defaults in `pantheon.upstream.yml`. |
| `# For more information ...` | Comment — link to Pantheon's `pantheon.yml` reference documentation: [https://pantheon.io/docs/pantheon-yml/](https://pantheon.io/docs/pantheon-yml/). |
| `api_version: 1` | Declares the configuration schema version Pantheon should use to parse this file. |
| `php_version: 8.3` | Pins the PHP runtime for all environments to PHP 8.3, overriding the upstream default. |

No web docroot, Drush, Solr, or Quicksilver overrides are set, so the site inherits those from its upstream. Add keys below `api_version` only when you need to change a platform default (see the [Pantheon YAML reference](https://pantheon.io/docs/pantheon-yml/)), then commit `pantheon.yml` via the Git workflow.

Because there is only one site, all the workflows in this guide apply to `mapbuilder`. When following the steps below, select the `mapbuilder` site in your Pantheon Dashboard before choosing an environment.

> **Note:** The theme and plugin list above reflects what is present in the site's files; confirm the active set in the WordPress admin dashboard before relying on it for an update.

---

## 3. The Dev-Test-Live Workflow Overview

Pantheon utilizes strictly isolated environments to protect your live site from breaking during updates:

```text
 [ Dev Environment ]  ───>  [ Test Environment ]  ───>  [ Live Environment ]
  (Code changes &             (Cloned database &         (Public-facing site)
   plugin updates)             visual validation)
```

* **Dev:** Where you make configuration changes, install or update plugins, or push custom code.
* **Test:** An exact clone of Live database/files used to test your updates before deployment.
* **Live:** Your public-facing production website. **Code is read-only here.**

---

## 4. Workflow: Routine Core and Plugin Updates (SFTP Mode)

Use this method for managing everyday updates to plugins, themes, and WordPress core via the WordPress admin dashboard.

> 🎥 **Video walkthrough:** [Updating a WordPress website in Pantheon (Loom)](https://www.loom.com/share/44058546e7984e5189b8332b633493d4?sid=3d194f67-d5fa-4580-8e1a-067e1fccbbb9)

### Step 1: Set Dev Mode to SFTP
1. Log into your **Pantheon Dashboard**.
2. Select your website and click on the **Dev** environment.
3. At the top of the screen, toggle the development mode from Git to **SFTP**.

### Step 2: Update Plugins and Themes
1. Click the **Site Admin** button in your Dev environment to log into your WordPress admin dashboard.
2. Navigate to **Dashboard > Updates**.
3. Select and update your plugins and themes.
4. Return to your Pantheon Dashboard. You will see a list of modified files ready to commit in the yellow status bar.
5. Write a short commit message (e.g., *Update Yoast and WooCommerce*) and click **Commit**.

### Step 3: Apply WordPress Core Updates
1. Look at your Pantheon Dev dashboard for an **Upstream Updates Available** notification banner.
2. If an update is available, click **Apply Updates** directly from the Pantheon UI.
3. *Note: Never update the WordPress core from inside the WordPress dashboard on Pantheon, as this will break platform configurations.*

### Step 4: Deploy to the Test Environment
1. Click the **Test** environment tab in your Pantheon Dashboard.
2. Under the **Deploys** tab, pull your recent changes forward from the Dev environment.
3. Check the **Clear Caches** box.
4. Open your Test site URL and thoroughly test your site's features.

### Step 5: Deploy to the Live Environment
1. Click the **Live** environment tab in your Pantheon Dashboard.
2. Deploy the changes forward from the Test environment.
3. Add a clear deployment message (e.g., *Deploying plugin updates to production*).
4. Review your live website to confirm everything is running smoothly.

---

## 5. Local Development (MAMP or Similar)

For deeper work — debugging, theme/plugin development, or testing changes without touching a Pantheon environment — you can run the site locally with **MAMP** (or any local PHP/MySQL stack such as Local, XAMPP, etc.). WordPress on Pantheon is pre-wired for this: `wp-config.php` automatically loads a `wp-config-local.php` file whenever it detects it is **not** running in a Pantheon environment, so your local credentials never reach the platform.

### Step 1: Pull the Code and Database

1. Get the codebase locally — download a **code** archive from the **Backups** tab in the Pantheon Dashboard and extract it into your local web root (e.g., MAMP's `htdocs`).
2. Download a recent **database** export from the **Backups** tab (or the **Database / Files** connection info) of the environment you want to mirror (typically **Live**).
3. In your local MySQL (e.g., via phpMyAdmin in MAMP), create an empty database and **import** the downloaded `.sql` file into it.

### Step 2: Create `wp-config-local.php`

The repository ships a template at `wp-config-local-sample.php`. Copy it to `wp-config-local.php` and fill in your local values:

```bash
cp wp-config-local-sample.php wp-config-local.php
```

Edit the new file with your local database connection and domain:

```php
define( 'DB_NAME', 'your_local_db_name' );
define( 'DB_USER', 'root' );           // MAMP default
define( 'DB_PASSWORD', 'root' );       // MAMP default
define( 'DB_HOST', 'localhost:8889' ); // MAMP default MySQL port

define( 'WP_HOME', 'http://localhost:8888' );
define( 'WP_SITEURL', 'http://localhost:8888' );

define( 'WP_DEBUG', true );
define( 'WP_DEBUG_LOG', true );
define( 'WP_DEBUG_DISPLAY', true );
```

> **Note:** Adjust the ports to match your MAMP (or other tool) configuration. The defaults above are MAMP's out-of-the-box values. Replace the auth keys/salts in the sample with unique values — you can generate a set from the [WordPress secret-key service](https://api.wordpress.org/secret-key/1.1/salt/).

### Step 3: Run and Verify

1. Start MAMP's Apache and MySQL servers.
2. Open your local domain (e.g., `http://localhost:8888`) in a browser.

> **Important:** `wp-config-local.php` contains local-only credentials and must **never** be committed to the repository — it is git-ignored by the Pantheon upstream. Local development is for your machine only; promote any real changes through the standard Dev → Test → Live workflow.

---

## 6. Adding Your SSH Key to Pantheon

Pantheon authenticates command-line connections (SSH, SFTP, Git, Terminus, and Drush) with your SSH public key rather than a password. Add your key once per machine before connecting from your terminal.

1. **Generate a key pair** (skip if you already have one — check for `~/.ssh/id_ed25519.pub`):
   ```bash
   ssh-keygen -t ed25519 -C "user@company.com"
   ```
   Press Enter to accept the default path and set a passphrase if desired.
2. **Copy your public key** to the clipboard:
   ```bash
   pbcopy < ~/.ssh/id_ed25519.pub
   ```
3. **Open the SSH Keys page** in your Pantheon workspace:
   [https://dashboard.pantheon.io/workspace/886e3bec-cc96-4870-8158-1c09b50ba855/personal-settings/ssh-keys](https://dashboard.pantheon.io/workspace/886e3bec-cc96-4870-8158-1c09b50ba855/personal-settings/ssh-keys)
4. Click **Add Key**, paste the contents of your **public** key (`.pub`) file, and save.
5. Allow a minute or two for the key to propagate.

> **Important:** Only ever paste the **public** key (`.pub`). Never share or commit your private key. Each developer adds their own key under their own Pantheon account.

---

## 7. Adding a User to the Site Team

To give a teammate access to the `mapbuilder` site, add them to the **site team** in the Pantheon Dashboard. Each member uses their own Pantheon login and SSH key.

1. Open the `mapbuilder` site in your **Pantheon Dashboard**.
2. Go to the **Site Settings** tab.
3. Go to the **Site Team** tab.
4. Click **Add Team Member**, enter the person's email address, and choose their **role** (e.g., Team Member or Admin).
5. Send the invite. The user receives an email to create or sign in to their Pantheon account; once accepted, they appear in the Team list with the assigned role.

After joining, each new member should add their own SSH key (see [Section 6](#6-adding-your-ssh-key-to-pantheon)) before using SFTP or command-line tools.

> 📖 **Reference:** [Pantheon — Manage Teams](https://docs.pantheon.io/guides/account-mgmt/workspace-sites-teams/teams#manage-teams)

---

## 8. Best Practices & Troubleshooting

* **Database Syncing:** If you need fresh data for testing, pull the live database down to your Dev or Test environments *before* running your updates. You can do this via the **Database / Files** tab in the target environment.
* **Backups:** Pantheon automatically creates backups before every deployment, but you can manually trigger a backup in the **Backups** tab of any environment prior to making structural changes.
* **Merge Conflicts:** If you modify files in SFTP mode and then try to push code via Git, you will cause conflicts. Always commit your SFTP changes to the dashboard first before pulling code down to your local machine.
