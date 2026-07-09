Install Node.js using a version manager so you can easily manage Node versions. Follow the section for your operating system.

- [Windows (nvm-windows)](#windows-nvm-windows)
- [macOS (nvm)](#macos-nvm)

---

## Windows (nvm-windows)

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

## macOS (nvm)

1. Install [nvm](https://github.com/nvm-sh/nvm#installing-and-updating) by running its install script in Terminal:

   ```bash
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
   ```

2. Close and reopen Terminal (or reload your shell profile) so the `nvm` command is available, then verify the install:

   ```bash
   nvm ls
   ```

3. List available LTS versions: `nvm ls-remote --lts`

4. Install the current LTS release: `nvm install <version>` (e.g., `nvm install 22.17.0`)

5. Set it as active and as the default for new shells:

   ```bash
   nvm use 22.17.0
   nvm alias default 22.17.0
   ```

> [!NOTE]
> The `curl` command above pins nvm `v0.40.3`. Check the [nvm releases](https://github.com/nvm-sh/nvm/releases) page for the latest version and update the URL if a newer one is available.

---

**Next:** [Installation](Installation)
