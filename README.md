# GameAIBase

I'm making a base for future projects in Unity because I like reusability lol.

Right now the agent patrols, waits and chases. I use gizmos in the Scene view to see what it's reacting to.

Made in Unity 6.3 LTS (6000.3.24f1), Universal 3D. To try it, open the project in Unity Hub, load the scene with the agent and hit Play. Turn on Gizmos in the Scene view if you want to see what I see when I test it.

Stuff I want to add

- sight and hearing sensors, maybe an investigate state for when the guard loses you
- steering, evading and flocking
- pathfinding with DFS, BFS, Dijkstra and A*. Path smoothing and Unity NavMesh would be good too
- a tic-tac-toe AI with minimax and alpha-beta pruning
- maybe some machine learning for picking when to patrol or chase
