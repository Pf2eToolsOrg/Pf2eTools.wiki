Pf2eTools has no API and little to no backend, meaning the installation process can be especially light, if only need little technical prowess. 
Below are instructions on how to do so, categorized by devices on which these instructions can be used on.

## PC / Server Install
1. Download Pf2eTools, either through unzipping the `pf2ools` and `img` packages on the [Releases](https://github.com/Pf2eToolsOrg/Pf2eTools.github.io/releases) page, or by [cloning the Github repository](https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/adding-and-cloning-repositories/cloning-a-repository-from-github-to-github-desktop).
2. Run `npm run build` in a terminal (Command Prompt) inside the Pf2eTools folder to build the website.
3. Run a webserver. Below is a list of simple and known webservers or ways to create a webserver, but any will suffice.

**Note that turning off the command line in which the webserver is running will also turn off the site.**

You can find out how to open the terminal (command prompt) on Windows [here](https://www.freecodecamp.org/news/how-to-open-the-command-prompt-in-windows-10/).

### Node.js
1. Install [Node.js](https://nodejs.org/en/download/).
2. Open the terminal (Command Prompt) and navigate to the Pf2eTools folder. The command to do so is `cd` (ex. `cd C:\Users\userName\Downloads`).
3. Install [http-server](https://www.npmjs.com/package/http-server) package. The command to do so is `npm install http-server -g`. `-g` will install the package globally.
4. Run the following command: `npm run serve:dev`. This runs a pre-made command in Pf2eTools to host the server.
5. Open [localhost:8080](http://localhost:8080) in your browser.

### Devd
1. Download [devd](https://github.com/cortesi/devd/releases) and move it to the Pf2eTools folder.
2. Open the terminal (Command Prompt) and navigate to the Pf2eTools folder. The command to do so is `cd` (ex. `cd C:\Users\userName\Downloads`).
3. Type and run `".\devd.exe" .`   
You can also add flags such as `-o` to automatically open the site in browser or `-l` to live-reload. See [devd's README](https://github.com/cortesi/devd#readme) for more information. 
4. Open [localhost](http://localhost) to access the site.

### Python
1. Install [Python](https://www.python.org/downloads/) (preinstalled on Mac and Ubuntu).
2. Open the terminal (Command Prompt) and navigate to the Pf2eTools folder. The command to do so is `cd folder` (ex. `cd C:\Users\userName\Downloads`).
3. Type and run `python -m http.server`. You may use `python -m SimpleHTTPServer` if you're using Python 2.x.
4. Open [http://localhost/](http://localhost) in your browser.

## Android
1. Install a webserver application. In these instructions, we'll be working off of [Tiny Web Server](https://play.google.com/store/apps/details?id=ar.com.lrusso.tinywebserver), but anything _should_ work.
2. Change the servers directory to where you have unzipped your Pf2eTools zip.
3. Turn on the server and open [localhost:8080](http://localhost:8080). Change the port number (`:8080`) in the URL if you have a different port in your application.