Below is an example of implementing a custom Wild Magic Surge handler using the ```WildMagic``` api. It was prompted by user ```alvro#7825``` and is called "Fae Surges". Each time a surge roll occurs and the spell does not cause a surge, the actor's secondary resource will be incremented by the spell level. Further d20 surge rolls will be reduced by this value, inevitably causing a surge after a several spells, which resets the secondary resource to 0.

<details>
<summary>Fae Surges Worldscript</summary>

```javascript
class WildMagicSurge {

  static init() {

    /* When called on by the WildMagic utility, register our surge handlers and pre checks */
    Hooks.on('wmsRegister', () => {
      /* use our modified inputs for the homebrew variants */
      WildMagic.registerHandler('Fae Surges', WildMagicSurge.faeHandler);
      ui.notifications.notify("Fae Surges Loaded!");
    });
  }

  /* surges on 1d20 <= spell level, reduced by number of charges */
  static async faeHandler(actor, surgeData) {

    /* increase the spell level by resource factor */
    const targetRoll = `${surgeData.spellLevel}`
    const surgeRoll = `1d20 - ${actor.data.data.resources.secondary.value}`
    let surgeResult = await WildMagic.templates.handler(actor, surgeData, targetRoll, surgeRoll);
    if (surgeResult.table) {
      setProperty(surgeResult, 'actorUpdates.data.resources.secondary.value', 0)
    } else {
      const newValue = actor.data.data.resources.secondary.value + surgeData.spellLevel
      setProperty(surgeResult, 'actorUpdates.data.resources.secondary.value', newValue)
    }
    return surgeResult

  }
}

/* When the WildMagic utility is ready, we can use its helpers
 * and register ourselves */
Hooks.on('helpersReady', WildMagicSurge.init)
```
</details>