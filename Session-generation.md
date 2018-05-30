Our [`Session`](https://github.com/jackbrookes/unity-experiment-framework/wiki/Session) component contains our [`Block`](https://github.com/jackbrookes/unity-experiment-framework/wiki/Block) objects, each of which contains [`Trial`](https://github.com/jackbrookes/unity-experiment-framework/wiki/Trial) objects. These need to be manually created and ordered in the way our experiment requires.

# Generation

A common way to generate the blocks and trials for the session would be to call a generation method using the [`OnSessionBegin`](https://github.com/jackbrookes/unity-experiment-framework/wiki/Session#Events) UnityEvent. create a new Monobehaviour (Unity C# Component) attached 

# Why?

It is very common in human behaviour research to change the structure of the session