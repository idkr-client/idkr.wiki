## Running/Building idkr from the source code	 
Pre-built releases are cool but you may want to use the latest features/bugfixes.
This is a simple tutorial on how to get the idkr source code, install dependencies, and run or build the client.  

### Requirements
To run/build idkr you'll need:
- [Node.js](https://nodejs.org/en/download/) / [npm](https://www.npmjs.com/get-npm)
- [git](https://git-scm.com/downloads) or [GitHub CLI](https://cli.github.com/) (Optional for easier clone/pull operations)

### Downloading The Source Code
With git:
```sh
git clone --depth 1 https://github.com/Mixaz017/idkr.git
```

With GitHub CLI:
```sh
gh repo clone Mixaz017/idkr -- --depth 1
```

To update your local repository:
```sh
git pull
```

If you don't want to use git or GitHub CLI or don't have it, [Download ZIP](https://github.com/Mixaz017/idkr/archive/master.zip) and extract. You have to do this every time you want to update the client, so I recommend using git or GitHub CLI instead.

### Run Or Build the Client
After downloading the client's source code, make sure to install it's needed dependencies by typing:
```sh
npm install
```

After installing the dependencies you can run the client or build it.
 
If you want to run the client without building it:
```sh
npm start
```

If you want to build the client:
```sh
npm run dist
```
This will make a new folder called `dist` containing the executable binary files (`.exe`, `.dmg` or `.AppImage`). Running these will install/run the client.