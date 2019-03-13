**Overview:**
Although planks are an essential exercise for building overall core and back strength, it is possibly the most boring exercise ever devised.  Currently, the only way to keep yourself entertained while doing planks is to think about how much you'd rather be doing something else or contemplating how much time is left. It's my goal to make planks more fun by combining planks with an interactive game. I would like to design a stability board used while planking which also functions as a Simon memory game.

**Primary Components:**  
* Arduino Microprocessor
* 4 Multicolored LEDs (same colors as used in the Simon game)
* Buzzers 
* Gyroscope
* Display
* Start/Stop/Reset Button

**Primary Functions:**
1. The game function essentially like the Simon game, an LED lights and creates its corresponding tone with the buzzer, a random pattern is create and incremented by one for each pattern the user memorizes correctly. Each LED will be fixed to each of the four corners of the stability board.
2. It's the users job to tilt the stability toward each LED in the correct randomly generated pattern. The gyroscope tilt readings for x, y, z will be correlated to each corner of the stability board corresponding to the appropriate corner/LED on the board. 
3. The users score (how many patterns they have completed consecutively) will be displayed on some type of LCD or LED matrix display.
4. If the user gets the pattern wrong, a different buzzer tone will sound and the displayed scope will reset to 0 and the randomly generated LED light/buzzer pattern will start at 1 again and increment up 1 as the user achieves higher levels.  
5. Start, Stop, and Reset button will be implemented as well. 


