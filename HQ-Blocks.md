
**Index**
 1. [~~Project Setup (Recommended)~~](https://github.com/42-18/Integrated-Platform?tab=readme-ov-file#local-environment-setup)
 2. [Project Setup (working)](#project-setup-working)
 3. [Pre-Commit Hooks](#pre-commit-hooks)
 4. [VIP-GO Environments](https://github.com/42-18/Integrated-Platform/wiki/VIP%E2%80%90GO-Environments)
 5. Common Setup Errors & How to's
    * [Disable Two Factor Auth Locally](https://github.com/42-18/Integrated-Platform/wiki/Two-Factor-Auth-on-Local-Setup)
 6. 

--------
# Project Setup (Working)
### Prerequisites
Before setting up the local environment, ensure you have the following installed:

- **Node.js** v18 & **npm** v8
- **Composer** v2
- [**Docker Desktop**](https://www.docker.com/products/docker-desktop/)
- [**VIP CLI**](https://docs.wpvip.com/technical-references/vip-cli/installing-vip-cli/#install-vip-cli)
- [**WSL (Windows Subsystem for Linux)**](https://learn.microsoft.com/en-us/windows/wsl/install) _(Windows Only)_
  - Install WSL using the command:  
    ```sh
    wsl --install
    ```
  - Ensure WSL is set to version 2 for compatibility with Docker Desktop on Windows.

---

## Setting Up the Local Environment

### 1. Create a Basic Local Environment
Run the following command:
```sh
vip dev-env create --slug=insidehook
```

### 2. Configure the Local Environment
During the setup wizard, enter the following values:

- **WordPress Site Title**: `Insidehook local dev` → Press **Enter**
- **Multisite (y/N)**: `true`
- **PHP Version**: Select `8.1`
- **WordPress Version**: Select `6.6`
- **Source vip-go-mu-plugins**: Press **Enter** to accept the default (`Demo`)
- **Source Application Code**: Select `Demo` and press **Enter**
- **Enable Elasticsearch (needed by Enterprise Search)? (y/N)**: `false`
- **Enable phpMyAdmin (y/N)**: `false` _(Use Table Plus or Sequel Pro Ace)_
- **Enable XDebug (y/N)**: `true` _(Use `--vscode` when starting to enable XDebug)_
- **Enable Mailpit (y/N)**: `true`
- **Enable Photon (y/N)**: `false`
- **Enable Cron (y/N)**: `false`

Start the local environment:
```sh
vip dev-env start --slug=insidehook
```

If successful, the command line will display `STATUS` as `UP`.

---

## Updating the `--app-code` Option

1. Clone this repository to your local system.
2. Replace `/Users/example-user/insidehook` with the correct local path and run:
   ```sh
   vip dev-env update --app-code=/Users/example-user/insidehook --slug=insidehook
   ```
3. Restart the environment:
   ```sh
   vip dev-env start --slug=insidehook
   ```

---

## Importing a Database
1. Download the required SQL file and note its path.
2. Replace the path in the following command and execute it:
   ```sh
   vip dev-env import sql C:\Users\example-user\file.sql --slug=insidehook --search-replace="www.hoopshq.com,hoopshq.insidehook.vipdev.lndo.site" --search-replace="www.wondercade.com,wondercade.insidehook.vipdev.lndo.site" --search-replace="www.insidehook.com,insidehook.vipdev.lndo.site"
   ```
3. Wait for the process to complete, as it may take some time.

---

## Configuring Media Proxies
After importing the database, you can configure media files to load directly from the VIP Platform instead of downloading them locally:
```sh
vip dev-env update --slug=insidehook --media-redirect-domain=www.insidehook.com
```

---

## Enabling HTTPS in the Local Environment
For HTTPS setup, follow this guide: [Enable HTTPS for VIP Local Environment](https://docs.wpvip.com/vip-local-development-environment/enable-https/)

---

# Setting Up Pre-Commit Hooks

### Steps to Install Pre-Commit Hooks

1. Navigate to the `wp-content` directory and install dependencies:
   ```sh
   composer install
   ```
   or
   ```sh
   composer update
   ```
   _(This installs the required PHPCS libraries for the pre-commit hook)_

2. Download the `precommit.zip` file from [this link](https://drive.google.com/drive/folders/1dxDcScY8tqLz6LbBgivfJQV-ltclJpUO?usp=sharing).

3. Extract the zip file into the root folder of the repository where the `.git` folder exists _(should be inside the `wp-content` directory)_.

4. Open a terminal and navigate to the `precommit` directory:
   ```sh
   cd precommit
   ```

5. Run the following command:
   ```sh
   composer install
   ```
   or
   ```sh
   composer update
   ```

### How It Works
Once set up, whenever you commit changes, the pre-commit hook will check staged files against PHPCS standards. If any issues are found, you will be prompted to fix them before committing.

---

This guide ensures a smooth and structured setup for the project. If you encounter issues, refer to the [Common Setup Errors & How-To's](#) section for troubleshooting tips.

