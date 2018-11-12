### In the 'connections' commit, the following was changed: ### 

* map matrix structure - x, y are renamed and z is removed since it is unnecessary (it is already stored in height)
* ****map_connections.txt**** file added, which stores connections between teleports, keys/doors and switches/elevators
* ****map_store_connections()**** function added - function that stores remaining field data in the map matrix
* initialize() renamed to glut_initialize() and new initialize() function added (minor update)


***

_TODO: Update create_map function()_

![connections commit](https://github.com/MATF-RG18/RG82-telepromtic/blob/master/screenshots/03.png?raw=true)