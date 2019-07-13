**This software has no effect on the final behavior of your software**

This is 'compile' software. This software allows you to build all C and CPP source file in a simplified way.

To get more info use '--help' command. 

# In this wiki we will see same example.
This software has different modes. 

You can in check which mode you are whit this way:

![](https://i.imgur.com/901ruGP.png)

Let's examine them one at a time.

# Normal mode
Suppose you are in this condition:

![](https://i.imgur.com/7Q0kC4r.png)

To build this source file, likely, would you use:

    g++ dijkstra.cpp -o dijkstra

and this, likely, work always. 

However, especially when debugging, using this kind of command is extremely tedious.

Try this way:

![](https://i.imgur.com/zY8mNN0.png)

No output then all done!! 

So, 'compile' software searched for a compatible file that contained a main and generated a compile command.

And if we have problems?

Suppose you source file use an external library, for example 'allegro.h'. In this case we have:

![](https://i.imgur.com/VRzZlBX.png)

How to fix it?

First step is to add the library. So, use this command to add an external library:

![](https://i.imgur.com/zzNsPJG.png)

No output, well!! Now you can try a '-l' command:

![](https://i.imgur.com/drvXoyi.png)

A warning, for the moment let's ignore it. However, the compilation was successfully completed.

Ok it works. But which command was used? You can use this parameter to view ALL generated command:

    compile --view-register

This command will open your default editor and will show you the generated command, with other info.

Suppose now to have this issue:

![](https://i.imgur.com/4pmqmpZ.png)

You should be know how to solve this problem editing the source file. But, if you would't do it? Use '--debug' parameter:

![](https://i.imgur.com/K3NBaG3.png)

A red text is never a good notice. But, if you are sure, your file will be builded. However you must expect it to malfunction.

However, the use of the '-d' and '-l' parameters is tedious. We activate the advanced mode.

By default this mode is enabled, but you can active it whit this command:

![](https://i.imgur.com/Ez2Jlr8.png)

# Advanced mode

Remember the parameters' -d 'and -'l'? forget them.

'Compile' will look at the outcome of a compilation and make up to 3 compilation attempts. Beyond the third attempt, if it fails, the error is shown on the screen. Try it!

![](https://i.imgur.com/ntgQCRq.png)

Press return key:

![](https://i.imgur.com/7L4S0Pf.png)

(sorry for the language in this text, it will be translated as soon as possible)

What happened? 'Compile' was able to compile on the third attempt!

You can use the register to view a generated command. 

And if you wanted to see the generated commands each time? You can use the latest service.

Activate it whit this command:

    compile --set --show-command

I remind you that you can always see the status of the services with the command:

![](https://i.imgur.com/IUi2XHt.png)

Now, re-build:

![](https://i.imgur.com/LOqFANP.png)

All done. 

# How to change the executable name

Note:
1. all parameter that starting with '-' character do not influence the final name of the bin file.
2. the others parameters parameters instead yes. First is the name file, the second is the name of executable.

'Compile' don't care about the order of the parameters that starting with '-' character.

Same examples:

![](https://i.imgur.com/HUcjdHN.png)

Note that only last command get an error. The correct order is: file.cpp nameFile

# If i have a C file?

Nothing changes for you, use the same commands you saw above. 'Compile' will recognize the format and will act accordingly using 'gcc' instead of 'g++'.


# Autodetect main file

If you have a lot of source file, but only one have a declaration of a main function inside, the software will choose it. And this source file must contain the 'include' of the other files.

For example, you have:

![](https://i.imgur.com/cRFTnoP.png)

Which source file should choose the software? Let's see it.

![](https://i.imgur.com/2YYDO2D.png)

Now we analyze the warning, what does it mean? Simply, of all the compatible sources one only contained the declaration of a main function and that file was chosen.

And if multiple sources contain the 'main' function? We get:

![](https://i.imgur.com/ITbMBAV.png)

To solve we have to choose one source file:

![](https://i.imgur.com/TYuyFrC.png)






**PLEASE NOTE**

If your software has strange behavior it is definitely caused by a bug in your source, this software NEVER modifies your code.