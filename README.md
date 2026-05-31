# DS3 Dinamic GPARAM Editor (DS3DPE)
1. Install dotnet 9.0;
2. Unpack the game using UXM/Nuxe and patch the exe;
3. In the program, open the folder with parameters;
4. Connect to game.
Read the required file and specify the value to search for, save the file, and exit to the game menu. After that, the game will overwrite the value in memory, and you can search for it in the game’s memory. Each time you re-enter the menu, the addresses reset, and you’ll have to search for them again.
5. For example — Gundyr's arena, m40_00_0000.gparam.dcx: fog, 4 colour values under ID [0], add a temporary value, re-enter the menu and reload the map, the screen will turn white, enter 0.0 in the fields and the picture should return to normal.
