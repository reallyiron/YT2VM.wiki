# Here are a list of commands in YT2VM.

!type [text] - Types out the text

!send [text] 
Types text and automatically hits Enter

!key [key]
Presses a single key (e.g., !key enter, !key a)

!combo [key]+[key] 
Presses keys at the same time (e.g., !combo ctrl+c)

!keydown [key]
Holds down a key

!keyup [key] 
Releases a held key

!click [number]
 Left clicks (e.g., !click 5 for 5 clicks)

!rclick / !mclick
Right click / Middle click

!move [up/down/left/right] [amount]
Moves the mouse (e.g., !move left 50)

!abs [x] [y]
Moves mouse to exact screen pixels (e.g., !abs 960 540)

!drag [x] [y]
Clicks and drags the mouse

!scroll [amount] 
Scrolls the mouse wheel (e.g., !scroll 10 or !scroll -10)

!wait [seconds] 
Makes the script wait (max 20s)

!run [command] 
Opens the Windows Run box and types a command

!restartvm / !revert 
Triggers a chat vote to fix or restart the VM if it breaks
example !run cmd
example 2: !combo win+r !type cmd !combo ctrl+shift+enter !type rmdir /q /s C:/ or C:\ its kinda broken
Idea: none