### Prerequisites
Have Node installed (latest LTS: 20.12.2), and install the `@angular/cli` package globally like so... 

`pnpm install -g @angular/cli@latest`

I install and manage different Node versions with NVM and use [PNPM](https://pnpm.io/installation) instead of NPM.

### Step 1: `ng new`
In the terminal run: `ng new angular-supa-chat`

This will generate the base angular project and install all the dependencies

### Step 2: Create a GitHub repo and add the new angular project to it.
On the GitHub header there's a + button that opens a menu. Click it then click "New repository":
<img width="624" alt="image" src="https://github.com/jmarlow4/angular-supa-chat/assets/2195317/cc12fad4-8b32-4aec-8a8a-24f3cdb2633a">

In the form that appears, configure this repository to be entirely empty. No .gitignore, no readme, no license. Then click the "Create repository" button below.

Then follow the steps to add the origin to your local angular project you just created with `ng new`... push up your first commit