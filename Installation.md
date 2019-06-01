# Installation

**I may provide some sort of installer, once there is no more coding to be done.**

The [original instructions](https://github.com/nklerk/neeo_driver-kodi/blob/master/README.md#getting-started) are still valid (mostly).

## Optional reading

This is essentially just a Node.js module. There are loads of docs covering Node/NPM installation all over the web. You don't have to settle for this. Here is a couple of links to get you started:
* https://blog.codeship.com/node-js-tutorial/
* https://www.youtube.com/watch?v=U8XF6AFGqlc
* https://github.com/nklerk/neeo_driver-kodi#getting-started

## Procedure

1. Download and install [Node.js](https://nodejs.org/en/download/) and [Bonjour](https://bonjour.en.softonic.com/)
2. Clone or download [the driver](https://github.com/wuggawugga/neeo-driver-kodi/archive/master.zip) and extract
3. Open a shell and go to the new directory
4. Run `npm install` to set up dependecies
5. Finally run `npm start` to start the driver

Your driver should now be up and running. 

## Troubleshooting

The only (usual) problems I have ever seen have been solved by restarting the driver (_Ctrl+C_, `npm start`) and/or clearing the configuration (`npm run clearConfig`).

### Restarting

In the console, hit _Ctrl+C_ to stop and run `npm start` to restart the driver.

### Clearing the configuration

Run the command `npm run clearConfig` to reset the configuration.






