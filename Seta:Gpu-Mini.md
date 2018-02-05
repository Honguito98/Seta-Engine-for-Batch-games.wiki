The most basic game engine almost ready to use.

Features:
* Easy to program
* Basic collision detection
* Custom color per line
* Basic load/save state

Has some drawbacks:
* Slow rendering
* Does not work on Windows XP
* Limimted char variety
* Limited colors
* Limited keyboard keystroke detection: no special keys like arrow keys, F# Keys, just alphanumeric keys.

Programing
----
Programing is done by modifiying the engine itself. The source code have comments about it is functionality.
So, download and edit your copy of Seta:Gpu Mini!

### Changing screen layout
You can add nice player status by adding a small piece of code.
First you will need to locate the text:


>  		%== Screen Rendering ==%
>  		
>  		Set Key=&Cls
>  		For /F "Tokens=1-2" %%x in ("!XMin! !XMax!") Do (
>  			For /L %%a in (!YMin!,1,!YMax_!) Do (
>  				Findstr /A:!C[%%a]! "." "!L[%%a]:~%%x,%%y!?\..\Tmp"
>  			)
>  		)
>  		Echo;Coins: !Coins!


In this case, will show 'coins: #' below of our level content.
If you want that this text appears on top the level, swap the **Echo;Coins: !Coins!** line to the **For**.

For example:

> 		%== Screen Rendering ==%
> 		
> 		Set Key=&Cls
> 		Echo;Lives: !Lives!   Score: !Score!    Coins: !Coins!    Level: !Level!
> 		For /F "Tokens=1-2" %%x in ("!XMin! !XMax!") Do (
> 			For /L %%a in (!YMin!,1,!YMax_!) Do (
> 				Findstr /A:!C[%%a]! "." "!L[%%a]:~%%x,%%y!?\..\Tmp"
> 			)
> 		)