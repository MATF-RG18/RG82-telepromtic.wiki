### In the 'connections' commit, the following was changed: ### 
1) map matrix structure - x, y are renamed and z is removed since it is unnecessary (it is already stored in height)
2) ****map_connections.txt**** file added, which stores connections between teleports, keys/doors and switches/elevators
3) ****map_store_connections()**** function added - function that stores remaining field data in the map matrix
4) initialize() renamed to glut_initialize() and new initialize() function added (minor update)

Updating create_map function() still remains to be done.

![connections commit](https://github.com/MATF-RG18/RG82-telepromtic/blob/master/screenshots/03.png?raw=true)