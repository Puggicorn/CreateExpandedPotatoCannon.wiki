This is the wiki page, currently it is barebones because I don't really know how to organize it.

> //Explosion action
> "on_entity_hit" //and/or// "on_block_hit": {
>     "type": "create_expanded_potato_cannon:explosion",
>     "radius": 2.0, //Determines explosion power, including damage.
>     "causes_fire": false, //Determines if the explosion causes fire
>     "interaction": "block" //values: "none", "mob", "block", "tnt" - Essentially determines how the explosion behaves.
>   }
> //Lightning action (Add both if you want it to work as intended)
> "on_entity_hit": {
>     "type": "create_expanded_potato_cannon:lightning_strike"
>   },
>   "on_block_hit": {
>     "type": "create_expanded_potato_cannon:lightning_strike"
>   }