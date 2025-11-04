### ==++ Welcome to the Prelude-in-C wiki! [Under Construction] ++==
* ~~Handle both Edge Cases code logic (if **Ball** or **Cueball** is obstructing in rack position when **Reracking**)~~
> // TODO: Handle edge case where lastBall interferes with rack spot (move to head spot)
> 
> // TODO: Handle edge case where cueBall interferes with rack spot (move to kitchen)
* ~~Check whether **Cheat Mode** pocketing 15 balls **triggers Reracking** as it should? There is one bug: using Cheat Mode ("G" Key) to drag Straight Line Pool Mode balls into the pocket doesn't update the score ! Also it's using 8-Ball Pool Mode logic even in Straight Line Pool Mode. Maybe Cheat Mode code logic needs revamping?~~
* ~~When selecting "Straight Pool" game mode from Dialog dropdown menu, show small text field (3 numerals width (aligned to right of bottom Game Mode Dropdown Menu) to enter # Of Balls To Win (**Balls Threshold**), whilst serializing this. Also ensure Cheat Mode reads the Balls To Win custom value (does not hardcode it.) The default prepopulated value should 25 initially until explicitly specified. Update hardcoded references to this new variable custom value in my codebase. Allowed values should range 1-999 and Input validate this field on hitting OK if invalid revert to default 25. When "8-Ball Billiards" game mode is selected this textfield should be disabled (grayed-out.)~~
* Add Practice Mode & AI Logic & Code For ToDos: no fouls (where anything goes)/ cueballrespawns if pocketed (w/o foul message)/ can sink any ball/ no 8ball pocketed loss after all balls sunk (no win conditions either)/ rerack balls when all balls sunk/ no Player1or2 Info DrawUI() yet in the Y coordinate position (and X in the center of the window area) of where Player 1/2 Info text is drawn can you instead draw the text "Practice Mode"?/ But how will switchturns() work? / No AI's logic/ cheatmode for nine ball? multidifficulty AI smarter shot prediction & strategy —currently it just makes contact /w edges of lowered-numbered ball without aiming them into the pockets? save+load serialization correct? How do I make the Balls Speed move much faster & shot collisions impact much greater?
* Player SwitchTurns() should end sooner, that is, the balls should stop motion quicker —it's taking too long for the next Turn ! So make the balls come to rest quicker. Currently it takes almost 10 seconds for a turn to end (painfully slow.)
* Improve **AI Aiming** Targeting Decision Making (Advanced Sophisticated Approach)

***

* 10,022 lines of code (10k+) !