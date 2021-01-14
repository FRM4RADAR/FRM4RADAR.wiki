== Set-up the Disdrometer ==
- set up the Parsival on the pole and connect the cables to the PC and the electricity
- plug up the USB-Cable in the CP. In the CP, the USB-port is COM3 (see markers on the PC).
- the Disdrometer starts when electricity ins plugged in.
- the measurements mode is already set (see below the configuration) and the instrument ready to use.

== Operation of the Disdrometer ==
- To operate the Disdrometer the you need 
	- the Advanced Serial Datalogger (ASD) - shortcut on the desktop (Folder with the data: C:/ASD/PARSIVAL)
	- a terminal to change settings and controls the Parsival - we installed and configured hTerm - shortcut on the desktop
- User manual can be cloud under - C:/Software/OTT_Parsival_Software/Documentation
- There is also a software from OTT installed bu we do not use it for operation

== About the terminal ==
- used to control the Parsival can change settings
- If set correct (COM3 and Baud=19200) settings can be changed and the Parsival controlled
- When stating the hTerm you can load the ‘Config_Parsival.cfg’ and all the right settings will be set to the program.
- Program can only connect when the ASD is not running! So you have to stop the data logging and then you can change settings
- We changed the default settings to
-> cs/m/s/%01;%02;%03;%07;%08;%09;%10;%11;%12;%13;%14;%16;%17;%18;%22;%24;%25;%90;%91;%93/r/n<CR> 
   (See manual section 11.2 for further explanations)
-> the settings are applied after sending   
   cs/m/m/1<CR>
-> the station ID/ Station name is st to NORUNDA
- please run the settings above for the FRM4Radar project.

== Some useful commands for the Terminal operation ==
- Setting the measurement time interval -> cs/i/30<CR>
- Chang station name -> CS/K/xxxxxxxxxx<CR> = cs/Parsivelx<CR>
- Chang the heating settings -> cs/h/x/<parameter><CR>
Some of these settings can also be changed using the OTT software, but we never used it.
		
== About ASD ==
- records the data coming from the PARSIVAL
- DO NOT CLOSE THE PROGRAM! If the program is not running, no data are logged.
- should start when windows is starting. So if there is a electricity gap the PC and the software starts from itself.
- data are saved in a *.txt file. 
	Data structure: parsivalYYYYMMDD.txt
	Folder: C/ASD/PARSIVAL/
- The default settings are stored in a ‘backup’ called FRM4RADAR. To load these settings go to Commands -> Restore the configuration from backup -> and select a file
 - When the data stream is coming every 30s. When new data are saved a new line appears on the screen!
- The software creates one file per day
- Time stamp is UTC (same as PC time)
- The data are ordered according to ‘c%01;%02;%03;%07;%08;%09;%10;%11;%12;%13;%14;%16;%17;%18;%22;%24;%25;%90;%91;%93’. So please see the manual for more information.

