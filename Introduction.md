# Introduction

One of the powerful features of Flexiript is its scripting engine. This document will introduce you to the new scripting environment and language.

Flexiript scripting is very simple, with only a handful of concepts to learn. Here is what it looks like:

```
a = 5;
if a < 10 then
     Dialog.Message("Guess what?", "a is less than 10");
end
```

***Note:*** *this script is only a demonstration. Don’t worry if you don’t understand it yet.*

The example above assigns a value to a variable, tests the contents of that variable, and if the value turns out to be less than 10, uses a Flexiript action called `Dialog.Message` to display a message to the user.

New programmers and experienced coders alike will find that Flexiript is a powerful, flexible yet simple scripting environment to work in.



## A Quick Example of Scripting in Flexiript

Here is a short tutorial showing you how to enter a script into Flexiript and preview the results:

1. Open your Flexiript DevKit.
2. Select the Sandbox tab.
3. Navigate to the Sandbox/Button1/Actions folder.
4. Edit the OnClick event using Notepad++.
5. Type in the following text:  `Dialog.Message("Title", "Hello World");`
6. Save the file and close Notepad++.
7. Click Sandbox > Refresh in the Flexiript DevKit.
8. Once the application is running, click on the button that you created.

Congratulations! You have just made your first script. Though this is a simple example, it shows you just how easy it is to make something happen in your Flexiript Devkit. You can use the above method to try out any script you want in the Flexiript engine.