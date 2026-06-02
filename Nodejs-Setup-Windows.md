Install Node.js on Windows using nvm-windows so you can easily manage Node versions.

1. Download and install [nvm-windows](https://github.com/coreybutler/nvm-windows#installation--upgrades) using the **nvm-setup.zip** file

   ![nvm-windows install directory](images/nvm-windows-install-directory.png)

2. Open PowerShell **as Administrator** and verify the install: `nvm ls`

   ![nvm ls](images/nvm-ls.png)

3. List available versions: `nvm list available`

   ![nvm list available](images/nvm-list-available.png)

4. Install the current LTS release: `nvm install <version>` (e.g., `nvm install 22.17.0`)

   ![nvm install version](images/nvm-install-version.png)

5. Set it as active: `nvm use <version>` (e.g., `nvm use 22.17.0`)

   ![nvm use version](images/nvm-use-version.png)

---

**Next:** [Installation](Installation)
