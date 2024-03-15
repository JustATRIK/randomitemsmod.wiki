# Commands
### Game start/end
* ```/ri_start [delay]``` starts the game with a specific items delay. To start the game with default ticks, use this command without the ```[delay]``` argument.
* ```/ri_stop``` force stops the game without a winner or effects.
* ```/ri_stop_quite``` force stops the game without a winner or any messages.
### Default item delay
* ```/ri_set_def_items_time <delay>``` set the default item delay to a specific value and then return it.
* ```/ri_decrease_def_items_time <delay>``` decreases the default delay by a given number and then returns the total delay.
* ```/ri_increase_def_items_time <delay>``` increases the default delay by a given number and then returns the total delay.
### Spawns
* ```/add_spawn <pos>``` add spawn at a specific position. 
* ```/remove_spawn <pos>``` removes spawn at a specific position. 
* ```/remove_all_spawns``` removes all spawns. 
### Items configuration
* ```/add_banned_item <item>``` adds an item to the banned list, so players will never get it. 