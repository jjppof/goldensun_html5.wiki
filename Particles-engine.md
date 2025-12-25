* **`total`** `[number]`: the number of particles that will be emitted. Default is 1.
* **`repeat`** `[number]`: the emitter will repeat the emission of the number of particles set in `total` by the number of times set in this property spaced out by the interval time set in `frequency`. Default is 1.
* **`frequency`** `[number]`: the interval time between each emission in ms.

On its own, a single emission setup will emit just one particle. But let's say you want to emit 30 particles, then you can use the total property:

```
{ total: 30 }
```

This will emit 30 particles all at the same time. A more common requirement is to emit the particles over a period of time. For this, you can use the repeat property:

```
{ repeat: 29, frequency: 500 }
```

The line above will emit 30 particles as well, but this time they will be spaced out by 500ms each (as controlled by the frequency). Why is the repeat value 29? It’s because emit always emits 1 particle as default, so you want to repeat that process another 29 times, giving you 30 emissions in total. You can combine repeat and total together:

```
{ total: 4, repeat: 9, frequency: 2500 }
```
 
Here, the emitter will emit 4 particles at once (the total property), then it will wait for 2.5 seconds (frequency) and emit another 4 particles. This process will repeat 9 times. By the end of it, the emitter will have emitted 40 particles in total (4 * 10).