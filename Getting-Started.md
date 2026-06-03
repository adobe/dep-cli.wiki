# Getting Started

> **Prerequisite:** Node.js must be installed on your machine. If you are on Windows and need to install Node.js, see [Windows Installation](#windows-installation) below.

## Installation

1. Clone or download the `dep-cli` repository to your local machine
2. Open your terminal:
   - Windows: PowerShell
   - Mac: bash
3. Navigate to the `dep-cli` directory

   ![root cli directory](images/root-cli-directory.png)

4. Install dependencies: `npm install`

   ![npm install](images/npm-install.png)

5. Start the CLI: `npm start`

   ![npm start](images/npm-start.png)

6. To exit at any time: `CTRL`+`C` (Windows) or `Command`+`.` (Mac)

---

## Updating

If you already have the CLI cloned and want to pull the latest version:

1. Navigate to the `dep-cli` directory
2. Pull the latest changes: `git pull`
3. Update dependencies: `npm install`

`npm install` is a no-op if nothing changed, so it is safe to run every time.

---

## Environment Setup

The CLI deploys artifacts to a sandbox defined by an environment file. You must create your own `env.json` file before using the CLI.

1. Copy `envFiles/sample-env.json` and give it a new name (e.g., `my-env.json`)
2. Open the file and update the following fields with your [Adobe Developer Console](https://experienceleague.adobe.com/en/docs/experience-platform/landing/platform-apis/api-authentication) project credentials:

| Dev Console Value | Env File Field |
| --- | --- |
| CLIENT ID | `API_KEY` |
| Client Secret | `CLIENT_SECRET` |
| Organization ID | `IMS_ORG` |
| Scopes | `SCOPES` |

3. Set `SANDBOX_NAME` to the sandbox you want to target
4. Save and close the file

> You will be prompted to enter the environment file name when running CLI commands and can reuse the same file across commands.

---

## Windows Installation

If you need to install Node.js on Windows, use nvm-windows:

1. Download and install [nvm-windows](https://github.com/coreybutler/nvm-windows#installation--upgrades) using the **nvm-setup.zip** file
2. Open PowerShell **as Administrator** and verify the install: `nvm ls`

   ![nvm ls](images/nvm-ls.png)

3. List available versions: `nvm list available`

   ![nvm list available](images/nvm-list-available.png)

4. Install the current LTS release: `nvm install <version>` (e.g., `nvm install 22.17.0`)

   ![nvm install version](images/nvm-install-version.png)

5. Set it as active: `nvm use <version>`

   ![nvm use version](images/nvm-use-version.png)
