This is 'compile' software. This software allows you to build all c and cpp source file in a simplified way.

To get more info use '--help' command. 

# In this wiki we see same example.
How you could know, this software has different modes. 

You can in check which mode you are whit this way:

![](https://i.imgur.com/901ruGP.png)

Let's examine them one at a time.

# Normal mode
Suppose you are in this condition:

![](https://i.imgur.com/7Q0kC4r.png)

To build this source file, likely, you would you use:

    g++ dijkstra.cpp -o dijkstra

and this, likely, work always. 

However, especially when debugging, using this kind of command is extremely tedious.

Try this way:

![](https://i.imgur.com/zY8mNN0.png)

No output, all done!! 

So, compile software searched for a compatible file that contained a main and generated a compile command.

And if we have problems?

Suppose you source file use an external library, for example 'allegro.h'. In this case we have:

![](https://i.imgur.com/VRzZlBX.png)

How to fix it?

First step is to add the library. So, use this command to add an external library:

