Select by location lets you select certain features based on the physical locations of others. For example lets say I have some poles for a transmission line and I want to find out which properties they are on. I could also do an intersection but maybe I don't want to create a new feature class and I just want to generate a list from the attribute table.

- `Selection` >> `Select By Location`
- Target layer is the layer you want selected
- Source layer is the layer you are using to select the target layer
- Spatial selection method (basically different variables of intersection)
- Apply a search distance allows you to have a defined selection buffer if you want more than just what is intersected.

The following is an example of using power poles to select the parcels they are on.

![selectbylocation](https://user-images.githubusercontent.com/10035308/27231525-b87ba3e4-5267-11e7-97a3-6bf86d7dbd96.PNG)

and this is the result:

![selected](https://user-images.githubusercontent.com/10035308/27231567-d56444d4-5267-11e7-8bf2-d3d1934763f9.PNG)
