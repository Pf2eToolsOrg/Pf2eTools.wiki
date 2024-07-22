Pf2eTools has no API and little to no back-end, meaning that the hardware and software requirements are especially light. This guide will walk you through the process of installing the site **locally**, which means that you can access it even if you're not connected to the internet.

By default, the installation will be **private**: it won't be accessible by other devices.

# In a nutshell

```
git clone https://github.com/Pf2eToolsOrg/Pf2eTools
cd Pf2eTools
npm i
npm run build
npm run serve:dev
```

# In detail

For standard computers and servers, the process is fairly similar, regardless of your OS.

- [Downloading the site](#downloading-the-site)
  - [`git clone`](#git-clone-recommended) (recommended)
  - [Static release](#static-release)
- [Building the site](#building-the-site)
- [Running the site](#running-the-site)
  - [NodeJS](#nodejs-recommended) (recommended)
  - [Python](#python)
  - [devd](#devd)
- [Updating the site](#updating-the-site)

You can also install the site on [Android](#android-installation).

## Downloading the site

You have two options to download the site. You can either use the command-line tool [Git](https://git-scm.com/), or you can simply download everything from the [Releases](https://github.com/Pf2eToolsOrg/Pf2eTools/releases) page.

The benefit of using [Git](https://git-scm.com/) is that you can handle updates much more smoothly, as well as preview unreleased test versions. The benefit of downloading a the [release](https://github.com/Pf2eToolsOrg/Pf2eTools/releases) is that it's marginally more lightweight (we're talking about ~30 MB less), and you don't need to install [Git](https://git-scm.com/).

### `git clone` (recommended)

1. Download and install [Git](https://git-scm.com/).
   - If you're on macOS, you might have it already installed (try `git version` in Terminal).
   - On Debian and Ubuntu, you can install it via `sudo apt-get install git-all`.
2. In the Command Prompt/Terminal, navigate to the directory into which you want to install the site.
   - On Windows, you can navigate to the directory of your choice in File Explorer. Once you're there, type `cmd` into the address bar at the top and press <kbd>ENTER</kbd>.
   - Otherwise, on all platforms, you can navigate using `cd <path>`: for example, `cd C:\Users\...\myFolder` on Windows or `cd ~/.../myFolder` on macOS and Linux.
   - **Note:** neither this directory nor any enclosing directory may contain contain a `#` or `&` character in its name.
3. Type and run `git clone https://github.com/Pf2eToolsOrg/Pf2eTools`. This may take a while!
4. Verify that a new directory called `Pf2eTools` exists.

### Static release

Simply download the `Pf2eTools-v###.zip` archive from the [Releases](https://github.com/Pf2eToolsOrg/Pf2eTools/releases) page and extract the compressed files into a directory of your choice. **Note:** neither this directory nor any enclosing directory may contain contain a `#` or `&` character in its name.

## Building the site

1. Install [NodeJS](https://nodejs.org/) along with its package manager, `npm`.
   - If you're familiar with command-line tools, you can instead use a [Node version manager](https://docs.npmjs.com/cli/v7/configuring-npm/install). Pf2eTools only updates its dependencies very rarely, so this is not strictly required.
2. In the Command Prompt/Terminal, navigate to the directory you installed the site into, as above.
3. Run `npm i`. This may take a while!
4. Run `npm run build`. This may also take a while!

## Running the site
Once you've installed Pf2eTools as above, this is the step you'll be repeating over and over again.

Bear in mind that this guide teaches you how to run the website _in the foreground_. This means that, if you close the Command Prompt/Terminal window running the website, your website will stop responding. Running the website _in the background_ is beyond the scope of this guide, but we've got some [pointers](#extensions)!

### NodeJS (recommended)

1. In the Command Prompt/Terminal, navigate to the directory you installed the site into, as above.
2. Run `npm run serve:dev`.
2. Open [localhost:8080](http://localhost:8080) in your browser.

### Python

1. Install [Python](https://www.python.org/downloads/). **Note:** Python is preinstalled on macOS and Ubuntu.
2. In the Command Prompt/Terminal, navigate to the directory you installed the site into, as above.
3. Run `python -m http.server`.
4. Open [http://localhost/](http://localhost) in your browser.

### devd

1. Download [devd](https://github.com/cortesi/devd/releases), extract it, and move it to the Pf2eTools folder.
2. Open the terminal (Command Prompt) and navigate to the Pf2eTools folder. The command to do so is `cd` (ex. `cd C:\Users\userName\Downloads`).
3. Type and run `".\devd.exe" .` (Windows) or `./devd .` (macOS and Linux).
   - You can add the `-o` flag to automatically open the site in browser, or the `-l` flag to live-reload.
   - See devd's [README](https://github.com/cortesi/devd#readme) for more information.
4. Open [localhost](http://localhost) in a browser.

## Updating the site

If you cloned the repository via [Git](https://git-scm.com/), simply run `git pull` from within that directory followed by `npm i` and then `npm run build`. **Note:** this will pull the latest, potentially unreleased version of the site, if changes have already been made since the last release. Although bugs are rare, they may occur! [Let us know](https://discord.gg/2hzNxErtVu) if you find anything unexpected.

If you downloaded the `.zip` release file from the [Releases](https://github.com/Pf2eToolsOrg/Pf2eTools/releases) page, delete it. Re-download the new package as if starting from scratch, although you can typically skip reinstalling [Node.js](https://nodejs.org/en/download/).

# Extensions

Once you've got the site running, you might be interested in customising things further. Here's some ideas—they're all outside the scope of this guide, but you're welcome to explore them. If you have any questions, we're always available on [Discord](https://discord.gg/2hzNxErtVu)!

- Automatically run your site in the background on start-up ([pm2](https://pm2.keymetrics.io/docs/usage/quick-start/))
- Expose your site to your local network (port forwarding)
- Expose your site to the internet ([OpenSSL](https://www.openssl.org/), the `npm run build:data:prod` and `npm run build:deploy:prod` scripts)
- Make homebrew edits to statblocks (`data/` directory)
- Contributing to the Pf2eTools project with data conversion, bug fixes, or new features ([Git](https://git-scm.com/), the **#pf2etools-general** channel in our [Discord server](https://discord.gg/2hzNxErtVu))

# Android installation

1. Download and extract the `Pf2eTools-v###.zip` archive from the [Releases](https://github.com/Pf2eToolsOrg/Pf2eTools/releases) page. **Note:** neither this directory nor any enclosing directory may contain contain a `#` or `&` character in its name.
2. Install a web-server application, such as [Tiny Web Server](https://play.google.com/store/apps/details?id=ar.com.lrusso.tinywebserver).
3. In the web-server application, change the server's directory to your extracted `Pf2eTools` directory.
4. Turn on the server and open [localhost:8080](http://localhost:8080) in a browser. If you changed the port number, modify the `8080` with your chosen port.
