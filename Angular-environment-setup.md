How to setup Angular environment for developing.

* [Setup Angular development environment](#setup-angular-development-environment)
  - [Linux](#linux)
  - [Windows](#windows)
* [Locally build and test the site](#locally-build-and-test-the-site)
* [Build deployment](#build-deployment)

## Setup Angular development environment

### Linux
This installs the NodeJS package manager, updates the package information, reinstalls the latest package manager, then installs Angular CLI.

From a terminal:

```bash
sudo apt install npm
sudo npm update
sudo npm install -g npm@latest
sudo npm install -g @angular/cli
```
### Windows
[Download node.js and npm](https://nodejs.org/en/) if you haven't. You can check by typing `npm --version` in a CMD or Powershell terminal (try the Windows Terminal from the Windows store or ConEmu).

From a Powershell terminal:
```PowerShell
npm update
npm install -g npm@latest
npm install -g @angular/cli
```

## Locally build and test the site

This builds and locally tests the site, the `--open` or `-o` argument automatically opens a new browser to the site. Use CTRL+C in the terminal to kill a process when you no longer want the process running.

From a terminal, in the repository working copy:

```bash
npm install --save
ng serve --open
```

## Build deployment

TODO