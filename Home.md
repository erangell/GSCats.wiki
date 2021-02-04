Welcome to the GSCats wiki!

Here is what I have found while playing GSCats.  I hope to learn enough to understand why these things happen and how to fix them.

- Initial boot has horizontal lines across the screen which make text hard to read.
  Adding the following STARTUP program fixes it, but not sure why:
`10 C0=12*4096+2*16+9`
`20 X=PEEK(C0)`
`30 Y=X-INT(X/64)*64`
`40 POKE C0,128+64+Y`
`50 ?CHR$(4)”-GSCATS”`

- Running GS self test and interrupting it with a reboot fixes the above issue.
- The volume name must be GSAPP in order for the game to run
- If a missile hits the border between the screens the game hangs
- If a player launches a missile which hits themselves the game hangs
- If a missle digs a hole that hits the bottom of the screen the game crashes to the monitor
- When a cat is already wearing a fan, and the player does not change the weapon, another fan drops from the sky


Enhancements:
- allow players to choose names of both cats
- when a player wins, when game exits, print a friendly message like
"Sprocket won!  Othello has been brought back to life for a future rematch."
- add music while the game plays (ex: El Senor Don Gato was a cat)  https://www.youtube.com/watch?v=KKlgXsF1vTk
- add sound effects for missle launch and impact.  Add cat sounds when players score.
- add splash screen while game loads
