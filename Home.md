Welcome to the ardublockly-micropython-v2 wiki!


Most of the things are easily laid out by imakkermatty. Here i will layout any specific changes or how to.


1. To open the main ide, go to ardublockly-micropython-master\ardublockly and open index.html

2. To make changes in blocks or introduce blocks from arduino to micrpython.
a. Uncomment reqd blocks from ardublockly-toolbox.js
b. go to ardublockly-micropython-master\blockly\generators\micropython and open reqd category eg io.js and do neccesary code changes as per present files.

3.  TO MAKE CHANGES TO THE TEXT INSIDE THE BLOCKS (Taking io.js CATEGORY AS EXAMPLE)
a. GO TO io.js file in 
ardublockly-micropython-master\blockly\blocks\arduino
Here you can find texts as per below
this.appendValueInput('STATE')
        .appendField(Blockly.Msg.ARD_DIGITALWRITE)
This block of code pushes whatever is written in the variable
ARD_DIGITALWRITE to the actual block on the html page.

b. Go to en.js in below directory
ardublockly-micropython PMU MOD\ardublockly-micropython-master\blockly\msg\js
Here you will all the string variables which contain the messages displayed on the blocks 
for example Blockly.Msg.ARD_DIGITALWRITE = "set digitial pin#";

