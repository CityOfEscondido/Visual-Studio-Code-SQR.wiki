# SQR Code Snippets

The SQR Extension for Visual Studio Code implements both syntax highlighting and code snippets. The syntax highlighting is mostly self-explanatory, but the snippets are not obvious unless you poke around inside the snippets/sqr.json file. Below are the snippets currently delivered with this extension. If you have ideas for more, please submit them via pull request, and we'll consider adding them to the package.

![SQR Snippets Demo](https://www.escondido.org/Data/Sites/1/media/video/SQR_Snippets.gif)

## General Instructions

Use and creation of snippets are documented on the Visual Studio Code site at https://code.visualstudio.com/docs/editor/userdefinedsnippets. To use one of the below snippets, type the prefix as shown, and IntelliSense should offer the snippet for selection (or use ctrl+space to make it pop up). Select the snippet to insert the snippet code block at the cursor. You can then tab through each placeholder variable and change the content to meet your program's needs.

## Code Snippets

### arr &mdash; Array definition starter
### def &mdash; Create a #define substitution variable
### eval &mdash; evaluate structure starter
### for &mdash; Create a "for" loop (while loop with supporting counter)
### get &mdash; Get a variable from an array
### if &mdash; Simple if structure
### ife &mdash; If/Else structure
### ifd &mdash; #ifdef structure
### ifde &mdash; #ifdef/#else structure
### ifnd &mdash; #ifndef structure
### ifnde &mdash; #ifndef/#else structure
### proc &mdash; Procedure stub
### procp &mdash; Procedure stub (with parameters)
### put &mdash; Put a variable into an array
### sel &mdash; Basic SQL select structure
### sqliv &mdash; SQL insert (values) statement starter
### sqlis &mdash; SQL insert (from select) statement starter
### sqlu &mdash; SQL update statement starter
### sqld &mdash; SQL delete statement starter
### while &mdash; Create a while loop structure
