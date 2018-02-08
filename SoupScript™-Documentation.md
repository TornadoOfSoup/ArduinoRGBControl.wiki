
SoupScript™ is a small programming language used for this Arduino-based RGB LED.
The following are all usable from within the makeshift IDE packaged with the program.

Here are most of the rules: 

* All commands are case-insensitive
* Lines that don't start with reserved keywords are ignored
* All time-related integers are in milliseconds.

Begin a program with `loop` to loop forever or `loop [x]` to loop `x` amount of times.

Note that some commands that require fast color changes, such as strobe, will not work properly if they are set to change too quickly. 

***

### `setColor [color]`  
  `[color]` takes either three RGB values or one hexadecimal value.  
  Example: `setColor 255 000 255` or `setColor 0xFF00FF`  
  Note: if using RGB values, each value must be exactly three digits long.  

### `sleep [milliseconds]`  
  `[milliseconds]` takes an integer value representing time in milliseconds.  
  Example: `sleep 500`

### `strobe [colorA] [colorB] [timeBetweenColorChanges] [numberOfCycles]`  
  `[colorA]` and `[colorB]` take hexadecimal values.  
  `[timeBetweenColorChanges]` and `[numberOfCycles]` take integers.  
  Example: `strobe 0xFF0000 0x0000FF 150 10` 

### `fade [colorA] [colorB] [time]`  
  `[colorA]` and `[colorB]` take hexadecimal values.  
  `[time]` takes an integer value representing the amount of time it takes to transition from colorA to colorB.  
  Example: `fade 0x000000 0xFF0000 2000`  

### `fadeBG [brightnessA] [brightnessB] [time]`  
  `[brightnessA]` and `[brightnessB]` take integer values from 0 to 255.  
  `[time]` takes an integer value representing the amount of time it takes to transition from colorA to colorB.  
  Example: `fadebg 255 0 2000`  

### `hitFade [color] [time]`  
  `[color]` takes a hexadecimal value.  
  `[time]` takes an integer value representing the approximate total time of the hitFade action in milliseconds.  
  Example: `hitFade 0xFF0000 500`  

### `hitFadeBG [brightness] [time]`  
  `[brightness]` takes an integer value from 0 to 255.  
  `[time]` takes an integer value representing the approximate total time of the hitFadeBG action in milliseconds.  
  Example: `hitFadebg 255 500`

### `breathe [colorA] [OPTIONAL colorB] [breathingFrequency] [totalTime]`  
  `[colorA]` and the optional `[colorB]` take hexadecimal values. If `[colorB]` is omitted, 0x000000 is used.  
  `[breathingFrequency]` takes an integer representing the speed at which the color breathes.  
  `[totalTime]` takes an integer representing the total amount of time for which the color will breathe until evaluating the next command.  
  Example: `breathe 0xAA0000 0x000000 800 5000`

### `breatheBG [brightnessA] [OPTIONAL brightnessB] [breathingFrequency] [totalTime]`  
  `[brightnessA]` and the optional `[brightnessB]` take integers from 0 to 255. If `[brightnessB]` is omitted, 0 is used.  
  `[breathingFrequency]` takes an integer representing the speed at which the color breathes.  
  `[totalTime]` takes an integer representing the total amount of time for which the color will breathe until evaluating the next command.  
  Example: `breathe 255 0 800 5000`

### `bg [on/off]`  
  `[on/off]` set to `on` to turn it on, set to `off` to turn it off.  
  Example: `bg on`  
 