7/2
　README.MDの内容に従ってインストールしても動作しない。

import DiceBox from "@3d-dice/dice-box";



Then create a new instance of the DiceBox class. The arguments are first a selector for the target DOM node followed by an object of config options. Be sure to set the path to the assets folder copied earlier. It's the only required config option.

const diceBox = new DiceBox("#dice-box", {
  assetPath: "/assets/dice-box", // required
});
Next you initialize the class object then it will be ready to roll some dice. The init method is an async method so it can be awaited or followed by a .then() method.

diceBox.init().then(() => {
  diceBox.roll("2d20");
});

Quickstart (sort of)
Install the library using:

npm install @3d-dice/dice-box
When installing the library, the terminal will ask you to identify your destination for static assets. This defaults to /public/assets and will timeout after 10 seconds. You can always manually move these files. They can be found in the @3d-dice/dice-box/src/assets folder. Copy everything from this folder to your local static assets or public folder.

This is an ES module intended to be part of a build system. To import the module into your project use:

import DiceBox from "@3d-dice/dice-box";
Then create a new instance of the DiceBox class. The arguments are first a selector for the target DOM node followed by an object of config options. Be sure to set the path to the assets folder copied earlier. It's the only required config option.

const diceBox = new DiceBox("#dice-box", {
  assetPath: "/assets/dice-box", // required
});
Next you initialize the class object then it will be ready to roll some dice. The init method is an async method so it can be awaited or followed by a .then() method.

diceBox.init().then(() => {
  diceBox.roll("2d20");
});