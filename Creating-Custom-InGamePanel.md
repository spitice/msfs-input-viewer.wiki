
So you cloned this repository, and want to try to customize Input Viewer? Awesome!

This page hopefully gives you some insights about how to develop InGamePanel addons on MSFS.

## InGamePanel

So, what is InGamePanel? They are the UI panels you can activate from the in-flight toolbar. I think the term `InGamePanel` is deprecated and replaced by the word **toolbar**, so I bet you've heard **toolbar** more often. Basically, they are pointing the same thing.

## Preparation

Before creating a custom InGamePanel, make sure you have installed the following tools on your Windows machine.

- MSFS
- MSFS SDK
- VSCode (or your favorite code editor)
- yarn (or your favorite package manager)

Let's take a look at those tools a little bit deeper.

#### MSFS and MSFS SDK

Surprisingly, MSFS SDK might be not a requirement to create InGamePanel. But I strongly recommend installing it so you can use **CoherentGT Debugger**, which is extremely handy when you are developing in-game UI components like InGamePanel on MSFS. It gives an inspector tool like the ones you can find on web browsers, and the ability to reload all resources used by your UI on the fly.

You can install MSFS SDK from DevMode in MSFS. See [SDK Overview](https://docs.flightsimulator.com/html/index.htm#t=Introduction%2FSDK_Overview.htm) on the official doc for more details.

#### VSCode

I recommend VSCode for code editor as this project is developed with TypeScript. But as long as you are confident about what you are doing, any code editor definitely works!

#### yarn

For package manager, I'd recommend using yarn v2 since its modern virtual package management system is extremely powerful and this project is designed to integrate with it. And some of the scripts described in `package.json` contain yarn-specific syntaxes, so if you are using other package managers, you might need to manually tweak those scripts to let them run.

## Project Structure

### Project directory

TODO

### Package directory

| File                                                 | Build by     | Can Be Reloaded |
|------------------------------------------------------|--------------|:---------------:|
| ContentInfo/yourname-addon-name/Thumbnail.jpg        | MSFS         |        ✅        |
| html_ui/icons/toolbar/ICON_TOOLBAR_ADDON_NAME.svg    | Copy         |        -        |
| html_ui/InGamePanels/AddonName/AddonName.html,css,js | Copy/Webpack |        ✅        |
| InGamePanels/IngamePanel_AddonName.spb               | MSFS         |        -        |
| layout.json                                          | MSFS         |        -        |
| manifest.json                                        | MSFS         |        -        |

So, they are mainly split into two categories:

#### Mandatory files to show your InGamePanel

These files are **must be created and pladed in the community folder before MSFS launches**. Otherwise, your InGamePanel won't be shown in the toolbar. However, you need to build those files by using the project editor in MSFS DevMode. How can we build those files even without MSFS is running?

You have the following options to mitigate this issue:

- After building those mandatory files on MSFS Dev Mode, copy them to community folder then restart MSFS
- Use other InGamePanel's files as placeholders
- Build the project via command-line tool (`Tools/bin/fspackagetool.exe`)

I strongly recommend building the files on MSFS, then restarting the sim, as it gives the opportunity to tweak your addon's project settings on the project editor.

## During Development

- Open **VSCode, CoherentGT Debugger (MSFS SDK), and MSFS**
- VSCode: `yarn watch`
  - webpack starts
  - `cpx` starts and watches `static/**/*` so static files will be copied to destination
- MSFS: Dev mode ON, open the project file (`input-viewer.xml`)
  - By doing so, MSFS will start watching the package destination (`Packages/your-addon-name`) and override the files located in the community addon directory, so you don't need to restart MSFS every time assets get updated.
- Start flight > InGamePanel will be loaded in the game
- CoherentGT Debugger: Open the InGamePanel
  - Whenever the assets used in the InGamePanel change, click reload

## Releasing your package

TODO


## Tips

#### Open the "Open Project" dialog when you are AFK

During the dialog is opened, MSFS process virtually stops so your CPU and GPU's load will significantly decrease and your electric bill might be saved.

#### Don't forget to turn off Dev Mode

While Dev Mode is activated, your flight logs, achievement stats, and mission progressions are not saved to your account.

#### Start a flight from somewhere middle in the ocean

As of SU5, the loading time for a new flight is extremely fast on my environment, but still, this gives you a little bit of improvement on loading time.


## Possible Improvements

#### Using React and/or other UI libraries

Using React is a great idea especially when your UI has much complexity. However, by default, you cannot use react dev tools, which gives a great number of insights about your UI. Without it, you need to manually find the bottlenecks on your react components.

See also:

[FlyByWire's react-msfs](https://github.com/flybywiresim/react-msfs)

#### Using dev tools via WebSocket

Some of the DevTools could be used via WebSockets.

#### Auto-update via watch

TODO

`window.document.location.reload(true);` and `LiveReload.startAutoReload(false);`

See also:

[MSFS 2020 WebUI DevKit](https://github.com/dga711/msfs-webui-devkit)


## Resources

The following resources might help.

- [MSFS SDK Doc](https://docs.flightsimulator.com/html/index.htm#t=Introduction%2FIntroduction.htm)
- [CoherentGT Performance Guide](https://coherent-labs.com/Documentation/cpp-gt/d9/df1/performance_guide.html)
- [FlyByWire's A32NX](https://github.com/flybywiresim/a32nx)
- [FlyByWire's react-msfs](https://github.com/flybywiresim/react-msfs)
- `fs-base-ui`
  - located on your **core** packages directory
  - for Steam users: `Steam/steamapps/common/MicrosoftFlightSimulator/Packages/fs-base-ui`
- [msfs2020-toolbar-window-template](https://github.com/bymaximus/msfs2020-toolbar-window-template)
- [MSFS 2020 WebUI DevKit](https://github.com/dga711/msfs-webui-devkit)
