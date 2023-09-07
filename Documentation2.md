# Anime Rate

## Before Starts
make sure to edit `src -> General.java -> ANIME_FILE_PATH & LOG_FILE_PATH` variables

## Files
`Main.java:` Run the program.

`Program.java:` Contains the main functions of the program such like:
* Handle user inputs.
* Add logs to `LOG.txt` file.
* Add and Retrieve anime from `sample-input.txt` file.
* Deal with cache.

`Anime.java:` Contains Anime class which used for save anime to cache.

`LRUCache.java:` Contains the LRUCache code which is the cache used in the project.

`global package:`
* `Constans.java:` Contains a punch of global variables.
* `TxtFile.java:` Contains global methods to deal with txt files.
