````Welcome to the electron wiki!

Electron Document - commands 

1.Install Electron as a development dependency:
  npm install electron --save-dev
2.Install Electron Forge to simplify packaging and distribution:
  npm install --save-dev @electron-forge/cli
  npx electron-forge import
3.Create main.js file in root directory of your project: 


  const { app, BrowserWindow } = require('electron');
  const path = require('path');

 let mainWindow;

 const createWindow = () => {
  mainWindow = new BrowserWindow({
    width: 800,
    height: 600,
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'), // Optional
      nodeIntegration: true,
    },
  });

  // Load React app
  mainWindow.loadURL('http://localhost:3000');

  // Open DevTools
  mainWindow.webContents.openDevTools();

  mainWindow.on('closed', () => {
    mainWindow = null;
  });
};

app.on('ready', createWindow);

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') {
    app.quit();
  }
});

app.on('activate', () => {
  if (BrowserWindow.getAllWindows().length === 0) {
    createWindow();
  }
});

4.Update package.json to add Electron configuration. Modify or add the following scripts:
  "main": "main.js",
"scripts": {
  "start": "react-scripts start",
  "electron-start": "concurrently \"npm start\" \"wait-on http://localhost:3000 && electron .\"",
  "build": "react-scripts build",
  "electron-build": "electron-forge make"
},

5.Install dependencies for concurrently and wait-on:
  npm install concurrently wait-on --save-dev
6.Run Your Application
  for development - npm run electron-start
  To package the app: npm run electron-build
7.Build the React app for production:npm run build

  

