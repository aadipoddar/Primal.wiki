![image](https://github.com/aadipoddar/Primal/assets/83405769/90837101-dc1a-42a5-9009-0c20c53434be)

## Level Editor Implementation
![image](https://github.com/aadipoddar/Primal/assets/83405769/7aeb6367-3553-495d-b6ce-da987489aa4b)

This is the object oriented way of implementing entities and components in the level editor.
The way we retrieve any information about these components is that we just go through the list and check if it has a component of its type.
If works fine as long as we are not going to do a lot of calculations on thousands of entities every frame of the game.

Game Entity is the base Class for other kind of game entities like lights and cameras.
Each Entity has components. One component that every entity has and is mandatory to have is transform.
It can have other components like script Geometry etc.

![image](https://github.com/aadipoddar/Primal/assets/83405769/254d57f4-876b-4024-a055-0ceddd0ce5c6)

### The Problem
In the engine side we have to process a lot of these information every frame, at least 30 - 60 time per seconds for thousands of entities. It is not good for the CPU as it is waiting there for the memory fetches to come in and do something with that and than waiting for the next piece of information.

## Game Engine Implementation
### Data Oriented 1.0
![image](https://github.com/aadipoddar/Primal/assets/83405769/317d8ec6-84e6-4f1b-bdf4-8b9e549a3bbb)
The Game Engine implementation is a bit more data orientated. We are using indices instead of instances.
If an entity does not have a particular component we use one of the invalid indices to indicate that the entity does not have the component.
Eg - We know that for every entity the geometry component is in the 3rd slot it that slot is -1 then that component is not present.
These are faster to process that the object oriented way


### Another Problem
Now we have a list of components. It was being repeated in every entity.
This introduces a lot of cache misses.

### Data Oriented 2.0
![image](https://github.com/aadipoddar/Primal/assets/83405769/006f9de8-9bbe-42ae-a804-f0ba88318027)

We give each type of index there own array.
Eg- If we are looking for geometries than we can go through the array of geometries without involving and any other element in between.
This is even faster.

## Indices
### Problem with Indices
![image](https://github.com/aadipoddar/Primal/assets/83405769/8080f4e2-ac5b-468d-9af9-1dd82423647f)

This is list of entity information and each slot has an index.
There is Entity no 2 sitting in 0002 and there is an object in the game engine referring to that entity but at some point we are going to delete the entity and add other another entity that will sit in the same slot because we will be reusing this slot to save space in memory. Now the reference to this entity is not valid anymore as the object will ask for the information it will get it from the new entity.

### Generational Indices
![image](https://github.com/aadipoddar/Primal/assets/83405769/f49cc3c5-ace7-4019-9d2d-63d4698cfc35)

We slice each index into 2 parts.
* Generation (8 bit or 10 depending on how often we are going to remove and add new entities)
* Index (index into the array)

Each time we put a new entity here we increment the generation (1 ,2...) index would remain same as it is in the 2nd slot of array
If now the object would request information about the entity in the index then we could compare the generations and determine if we are talking about same entity.

If there is a mismatch then we infer that the object has a reference to an old entity that does not exist and we can handle that case.

### Ignorable Problem
![image](https://github.com/aadipoddar/Primal-Engine/assets/83405769/67cb4348-8223-42b8-bd44-50df51ffc69c)

The generation is 8 bit which means if we do the removing and addition of entities 255 times then this will wrap around and became 0 again. In that case at that moment if someone will ask for the index then will still get the wrong entity.

### Solution
This is unlikely to happen but to solve it further we can use more than 8 bits like 10 then the chance of this bug happening will increase to 1024 generations.