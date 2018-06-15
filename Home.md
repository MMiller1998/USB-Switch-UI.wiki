# Cloning the repository
## Install Node.js
To use the Switch UI in the master branch, you'll need to install [Node.js](https://nodejs.org/en/download/) to your computer (which will come with [npm](http://npmjs.com)).

Use the command line or the GitHub Desktop app to clone the repo to your computer.

## Run the app from your computer
From the command line navigate to the directory you cloned the repo to and run:
```bash
# Installs modules/dependencies
npm install
# Runs the app
npm start
```

## Package the app for Windows
Add electron-builder to your devDependencies by running:
```bash
npm install electron-builder --save-dev
```

OPTIONAL: create a `build` directory in the root of your project and save icons for your app. They should be in `.png`(OSX), `.icns`(Linux), and `.ico`(Windows) format. The app will use the default electron icon if none are specified.

Add `"pack": "build --dir"` and `"dist": "build"` to the `"scripts"` section of your `package.json`. Create a new `"build"`secton in `package.json` and create desired fields. Consult the [electron builder wiki](https://www.electron.build/) to see all the ways you can customize your build. For packaging the app on Windows, create
```json
"win": {
  "target": "NSIS",
  "icon": "build/icon.ico"
}
```

Run `npm run dist` to start the build process. The executable should appear in the `dist` folder in the root directory.

Example of `package.json`:
```json
{
  "name": "switchUI",
  "version": "1.0.6",
  "description": "A minimal Electron application to turn on and off switch ports",
  "main": "main.js",
  "scripts": {
    "start": "electron .",
    "pack": "build --dir",
    "dist": "build"
  },
  "repository": "https://github.com/MMiller1998/pyUI.git",
  "keywords": [
    "switch",
    "UI",
    "switchUI",
    "whydidthistakeaweek"
  ],
  "author": "Jacob Chapman, Joshua Park",
  "license": "CC0-1.0",
  "devDependencies": {
    "electron": "^2.0.0",
    "electron-builder": "^20.15.1",
    "electron-packager": "^12.1.0"
  },
  "dependencies": {
    "electron-prompt": "^0.5.0",
    "ipc": "0.0.1",
    "menu": "^0.2.5",
    "remote": "^0.2.6"
  },
  "build": {
    "appId": "switchUI",
    "productName": "switchUI",
    "win": {
      "target": "NSIS"
    },
    "extraResources": ["./data/*config.txt"]
  }
}
```