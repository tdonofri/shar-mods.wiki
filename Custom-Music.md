In this tutorial, I will show you how to get the hex value of custom rsd files and put them into the level's rms file you intend to change. 

**Step One **

Firstly, you must have a 24000 hz stereo wav file. This is tricky to get, and requires both putting it into audacity, changing the **Default Sample Rate** to 24000 hz., and **resampling** the track to 24000 hz.

![](http://manual.audacityteam.org/m/images/3/3e/reference_quality_basic7.png)

![](https://lh3.googleusercontent.com/-xz-5x6w26_k/WBN-AwtzV1I/AAAAAAAAAm0/RH6MoGcjjXg/s0/audacity_2016-10-28_12-34-11.png)

**Simply replace 41000 with 24000; YOU MUST DO THIS EVERY TIME, EVEN IF THE DEFAULT RATE IS ALREADY 24000 hz, YOU MUST RECONFIRM EVERY TIME **

**Step Two **

Now we must export the wav file and find it's Size not Size On Disk (Silly me!) once inputted into a rsd file. Note: Size In Folder is the incorrect size, it must be Size
Also put the file in **YourMod/CustomFiles/sound/music/example.rsd **
Now you have to find the hex value of the file. Note: The Windows 10 Calculator seems to give me incorrect results, use an alternative if you can 

This is done by changing the calculator mode to Programmer
![](https://lh3.googleusercontent.com/-iNchpb6kF04/WBN9BHBZjTI/AAAAAAAAAmk/E4FUMOBEZNk/s0/calc_2016-10-28_12-28-00.png)

Now we will pad the hex value with zeros until it has Eight characters 
Then we will split the values into groups of Two and reverse the order of the entire set of numbers e.x. (3T 03 E4 00 turns into 00 4E 30 T3) 

**Step Three **
![](https://lh3.googleusercontent.com/-_h5AvrVa7Vc/WBN9PZXAAWI/AAAAAAAAAmo/-g2MBWHhrns/s0/HxD_2016-10-28_12-30-52.png)

Now we are going to input the hex value we have calculated into the rms file for whatever level you want to replace. Extract the rms file by opening **music01.rcf** in the game's directory. Find **l1_music.rms** inside and extract it. Now use this list to find the hex value for a song you intend to replace. Now open this up in a hex editor such as HxD. Use the search function and select **Hex Values** before you search. Also, be sure to select **All Directions** before you search.
![](https://lh3.googleusercontent.com/-51ZIjpREqDM/WBN9Q_wyDZI/AAAAAAAAAms/MTpBVzuT3BE/s0/HxD_2016-10-28_12-30-59.png)
 Now replace the value you searched with the value we found earlier for your rsd file. 

**Final Notes** 

Usually when people use an incorrect hex value, you will get this error: **Please Insert The Simpsons Hit & Run Disk 1** This can be fixed by undoing your change. Note, this error is not immediate, it happens after the length of the song's hex value is cycled once. Having a revisions .txt file is recommended. 

Credit for original tutorial: [Loren Goodwin](https://donutteam.com/forum/profile/duckdotexe/) 

Audacity image taken from: http://manual.audacityteam.org/man/quality_preferences.html