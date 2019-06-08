## Example
```
#
# Example:
#  68 (Presses d when the green button is pressed)
#  70 (Presses f when the red button is pressed)
#  74 (Presses j when the yellow button is pressed)
#  75 (Presses k when the blue button is pressed)
#  252 (Doesn't press any key when the orange button is pressed)
#
# For a null key the value is:
#  252
# A blank space will not count as a blank key, it will crash the program so please don't left blank spaces
#
# The numbers for each key can be found on the Keys.txt file
#
68
70
74
75
252
```
## Explanation
* Every number represents a key, the key list can be found in the [Keys.txt file](https://github.com/EXtremeExploit/GHCtoMania/blob/master/GHCtoMania/bin/Debug/Data/Keys.txt)
* Once there is a line that doesn't start with a # the next 5 lines will represent the keys to be pressed, the first line is when the green button is pressed, second for red, third for yellow and so on...
Once there is a line that does not start with a # no matter what the program will count that line and the program will crash if you map it incorrectly
* **DO NOT LEAVE A BLANK SPACE BETWEEN THE # LINES AND THE NUMBERS**
* For a null key (does nothing when pressed) use the number 252.