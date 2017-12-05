While the original intention was to display the outputs on the LCD screen, issues arose and the outputs were eventually changed to display via the 26 LEDs for the corresponding letters of the alphabet and a seven-segment display was used to display the numbers 0-9.    


The LEDs and seven-segment display  will display the current input from the user and change each time the user enters a new input. For example, should the user in first input a 'dot,' the LED corresponding to the letter 'e' will light up. Should the user proceed to input a 'dash,' the LED corresponding to the letter 'a' will immediately light up. Once the last possible input is reached (lets say the sequence dot-dash-dash-dash-dash, which corresponds to the number '1'), the LEDs and seven-segment display will go back to their original states where no LED is turned on.
A reset input was used to set any character back to the initial state if there was no state following the current input sequence. For example, the letter 'w' has a reset option while the number '1' does not since it will automatically go back to the initial state.

![](http://www.learnmorsecode.com/pix/learn.gif)