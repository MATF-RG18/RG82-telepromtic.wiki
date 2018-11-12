11.12.2018.

**### Changes:**

* Coordinate system moved that (0, 0, 0) is at the place of matrix (10, 0), where y = 0
  is in line with height = 0; this is intuitive with the view of map.txt file (map matrix)
* Camera moved to the (0, 8*CUBE_SIZE, 0) position where it has a good view on the map
* Height of the walls fixed (as scaling was not defined properly in create_map() function)
* Doors added beside the walls (orange cubes)
* Some colors of the map changed in create_map() function
* set_coeffs() support function added that will mostly be used in changing the diffuse
  material lighting component
* reset_material() function added which will be called to restore default material lighting
  settings after their change (all these components - ambient, diffuse, specular, 
  emission, shininess will be updated upon creating teleports); it is commented since teleports
  are not yet put int create_map() function


***
_TODO: Create keys, elevators, switches and teleports according to map position_

![walls change](https://github.com/MATF-RG18/RG82-telepromtic/blob/master/screenshots/05.png?raw=true)