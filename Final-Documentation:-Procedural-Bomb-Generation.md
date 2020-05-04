**Procedural Bomb Generation**

So in Keep Talking and Nobody Explodes, the main choice the player makes is how many modules
to pick from, ranging from 3 to 11. 

The bomb generation scripts spawns that number picked by picking from a list of modules(chosen/modified in inspector). 
After it picks one module, it removes it from the list to avoid repeated modules and puts it into a ModuleToSpawn list: the list of module to actually spawn. Then it picks the next module, up to the number given by the player(3-11).

Now there should a be a list of modules to spawn. One timer module is always added.

There are 12 locations to spawn each module. These locations are placed in a list of 12 elements. This list is shuffled so locations are randomized.

So now this shuffled list is iterated through. For the first one, it grabs the first element in the list of Modules to spawn, which there will always. Then this object is spawned at the location. Then it goes to the next element in the list. When there isn't any element in the list of ModulesToSpawn, then this will spawn a null module-orange casing module instead of a puzzle module to spawn.

By shuffling the location list, it makes it so the puzzles modules don't always spawn in the front side.

The bomb then randomly generates a number of extra stuff that will affect the puzzles: Batteries, Serial#, and indicators.
Each individual module then references this script to use these variables in the puzzle generation.

One caveat is we made six modules in total and there can be a max of 11 puzzle modules excluding timer. So there is an initial list of 6 modules. Then an additional list of the same 6 modules is created and only used if more than 6 modules are chosen by the player to be spawned.

