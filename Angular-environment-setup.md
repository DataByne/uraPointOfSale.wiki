Please use a Linux environment (Ubuntu 18.04+ releases appear to work well).

* [Setup Angular development environment](#setup-angular-development-environment)
* [Locally build and test the site](#locally-build-and-test-the-site)
* [Build deployment](#build-deployment)

## Setup Angular development environment

This installs the NodeJS package manager, updates the package information, reinstalls the latest package manager, then installs Angular CLI.

From a terminal:

```bash
sudo apt install npm
sudo npm update
sudo npm install -g npm@latest
sudo npm install -g @angular/cli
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