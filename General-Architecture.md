![image](https://github.com/aadipoddar/Primal/assets/83405769/95ead579-947e-4169-9f16-621eed5b4726)

The Game Engine itself is a static Library written in C++ and it will provide all the functionalities that is needed to run a game.
The Level Editor is written in C# and WPF.

The Engine will be completely independent of the level editor.

A DLL (Dynamic Link Library) is needed to facilitate the communication between the two.

There is also the game code that we need to write in C++ which is basically scripts that we can attach to game objects when we are making the game in Level Editor

***

![image](https://github.com/aadipoddar/Primal/assets/83405769/b37cb62d-28e6-465c-9d96-30071f5a1eca)

The Engine Library is used to link with the game code and use its functionality to create the final game.
The Game Code is loaded in the level editor in order to interactively develop the game.
We have different outputs in the game code whether to be loaded in the level editor or to be played as a final executable.

![image](https://github.com/aadipoddar/Primal/assets/83405769/34587089-7208-40dc-884a-c575fce4d7f2)

We need the Engine DLL and Game Code DLL in case of level Editor because we want to import functions from both DLLs.
Game Code contains the code for the entity script and it is also linked statically with the Engine Library. Same is for engine DLL just that is does not contain the Game Code.
We need to import a function from Game Code DLL that would give us the names of the scripts.

The Engine DLL holds the data like the instances of entity scripts and it has the Engine Code.
The DLL would ask the creation function which in The Game Code DLL to create an instance of the Entity Script and it would hold a pointer to that.
Game Code DLL does not have any data in it. It only has Game Code and functions to instantiate them.
The communication between the 2 DLLs goes via the Level Editor.
We need to import functions from Game Code DLL in the level editor and use them to retrieve information about the entity scripts and pass them to the Engine DLL so that it can create those entity scripts.