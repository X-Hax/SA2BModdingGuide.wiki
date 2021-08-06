# What are Tasks?

Sup bitches I'm now adding to this ;) Thank you Sora-san for inviting me to this!
```
Example Text:

| Name          | Character                 | Description                                                                         | Notes                 |
|---------------|--------------------------|--------------------------------------------------------------------------------------|-----------------------|
| 0000        | Pilot     | Sigma Alpha 2, heading due south over the city. We're on route, everything's a go.         |                                  |
| 0001      | Radio     | This is control tower; we have you on radar. Report cargo status of captured hedgehog aboard, over.           |                 |


Some workers can store pointers to workers of other types. There are also unique workers for some specific things - for example, Egg Hornet's jet fumes have a dedicated worker that stores texture animation data and current animation frame, Egg Viper has its own worker, Adventure Field NPCs have their workers per level etc. However, the most commonly used worker is `taskwk`. The structure is set up as follows:
```

