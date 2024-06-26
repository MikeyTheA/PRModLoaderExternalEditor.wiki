# Usable functions
## log(message)
prints out `message` into the logs tab in mod list

## error(message)
does the same as `log(message)` but in a red text

## getBattleScene()
returns the battleScene object from PokeRogue if it is found

## addWindow(name, showfunc, flags)
used to add a window that the user can look at using ImGui

* name -> title of your window
* showfunc -> a function to execute when showing your window, every frame, imgui functions should be used here
* flags -> flags for your window

default window flags: 
```
{
    open: false, // put it to true if you want it to be open on launch
    persistentOpen: true, // if you want it stay open on reload
    hidden: false, // if you want to hide it from the windows list
    noClose: false, // if you want it to not be closable with a x button in the title bar of the window
    initialWidth: 500,
    initialHeight: 440,
}
```

## getWindowOpenAccess(name)
returns the access function for the window of the given name

## hook(phase, func)
used to modify a phase before it runs
* phase -> name of the phase you want to hook
* func -> function you want to be ran when the hook gets initialized but before it gets ran

example code
```js
const god = (phase) => {
    if (phase.player) {
        const pokemon = phase.getPokemon();
        const oldDamage = pokemon.damage;
        pokemon.damage = (damage, ...args) => {
            if (data.getData('GodMode', false, true)) {
                damage = 0;
            }
            oldDamage.call(pokemon, damage, ...args);
        };
    }
};

hook('PostSummonPhase', god);
hook('SummonPhase', god);
```

## getInstalledMods()
returns an array of mods that are installed

# Events

## update()

fires every frame

```js
window.update = () => {
    log("new frame")
}
```

onPhasePush(phase)

fires when a new phase gets pushed, similar to using hook on a specific phase

```js
window.onPhasePush = (phase) => {
    log(phase)
}
```

cleanup

fires when the script is being reloaded or deleted

```js
// rest of the script
window.cleanup = () => {
    StarterSelectUiHandler.getValueLimit = oldGetValueLimit;
    StarterSelectUiHandler.tryUpdateValue = oldTryUpdateValue;
};
```

# Other stuff in the sandbox

## toggled
shows toggled state, true if script is toggled false if not, always true if script is not toggleable
```js
if(toggled){/*do something here*/}
```

## data
data that all scripts in your mod share
refer to the [data api](https://github.com/MikeyTheA/PokeRogueModLoader/wiki/Data-API)

## globalData
data that all mods share
refer to the [data api](https://github.com/MikeyTheA/PokeRogueModLoader/wiki/Data-API)

## ImGui
use the ImGui keyword to access ImGui specific functions and values such as ImGui.Text('Text')
to display text in your window, browse [here](https://flyover.github.io/imgui-js/example/) to look for what you need and then find it in the [source code](https://raw.githubusercontent.com/flyover/imgui-js/master/example/src/imgui_demo.ts)