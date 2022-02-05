## Install WSL

It is **highly** recommended that you install the Windows Subsystem for Linux and use Ubuntu, instead of trying to install all of the developer tools on Windows directly. Simply run the following command either in Windows Command Prompt or an administrator PowerShell and then **restarting**:
```
wsl --install
```
See [here](https://docs.microsoft.com/en-us/windows/wsl/install) for more details and troubleshooting.

## Install NVM and Node

The developer tooling we use uses Node for pretty much everything! The recommended way to install it is via Node Version Manager (nvm).

Install the `curl` utility in your WSL terminal:
```bash
sudo apt-get install curl
```

Install the latest version of nvm:
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
```

Finally, install the latest long term support version of Node via nvm:
```bash
nvm install --lts
```

See [here](https://docs.microsoft.com/en-us/windows/dev-environment/javascript/nodejs-on-wsl) for more details and troubleshooting.

## Install Visual Studio Code with Extensions

It is **highly** recommended that you use Microsoft's Visual Studio Code editor (not Visual Studio IDE) as it is really well integrated with both WSL and TypeScript... since these are all Microsoft's!