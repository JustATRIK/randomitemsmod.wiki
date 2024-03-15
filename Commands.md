# Commands
### Game start/end
* ```/ri_start [delay]``` starts the game with specific items delay. To start the game with default ticks, use this command without ```[delay]``` argument.
* ```/ri_stop``` force stops the game without winner and effects.
* ```/ri_stop_quite``` force stops the game without winner and any messages.
### Default item delay
* ```/ri_set_def_items_time <delay>``` set default item delay to specific value and then returns it. 
* ```/ri_decrease_def_items_time <delay>``` decreases default delay by given number and then returns total delay. 
* ```/ri_increase_def_items_time <delay>``` increases default delay by given number and then returns total delay.
### Spawns
* ```/add_spawn <pos>``` add spawn at specific position. 
* ```/remove_spawn <pos>``` removes spawn at specific position. 
* ```/remove_all_spawns``` removes all spawns. 
### Items configuration
* ```/add_banned_item <item>``` adds item to banned list, so players will never get it. 