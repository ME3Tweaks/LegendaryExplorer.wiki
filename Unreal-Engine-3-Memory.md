WORK IN PROGRESS

The Unreal Engine 3 memory system is designed to minimize the amount of memory used by avoiding duplication of assets when loading. This can lead to some confusion by users on how to ensure their modified objects are properly used.

Objects in memory consist of Exports. Unique objects are identified via their Instanced Full Path.
![Memory objects](https://i.imgur.com/rGnXms9.png)

Objects under TheWorld are stored under an object the same name as their level file, which ensures their uniqueness. This is automatically generated when the file loads.


Here's an example of a file loading, and how having naming conflicts outside of your changes will cause your changes to not take effect.
![Slide](https://i.imgur.com/6UpKwI5.png)