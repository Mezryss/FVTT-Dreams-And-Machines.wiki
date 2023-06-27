## Installation
To install this system, click Install System under the Systems tab in the Foundry menu, and paste the following manifest URL in the text field near the bottom:

`https://github.com/Mezryss/FVTT-Dreams-And-Machines/releases/latest/download/manifest.json`

![Screenshot 2023-06-24 at 11 42 04 PM](https://github.com/Mezryss/FVTT-Dreams-And-Machines/assets/124085763/452117e3-618c-47c9-831c-a6ccd4f0d182)

## Dice Macro
**Note:** This first sample macro is now available in an included compendium titled "Macros"!

If you'd like to create macros for dice rolls, here is a starting point:
```js
CONFIG.DreamsAndMachines.DicePrompt.promptForRoll({
    actor: actor ?? game.user.character
});
```

⚠️ **An `actor` is always required**, but you can also optionally include an `attribute` and a `skill`. These should be the lowercase, English name for the attribute or skill - for example:
```js
CONFIG.DreamsAndMachines.DicePrompt.promptForRoll({
    actor: actor ?? game.user.character,
    attribute: 'might',
    skill: 'fight',
});
```