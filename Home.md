Spyral is a music visualization program using Python. It was developed using Windows 10, and makes heavy use of the pygame and pysimplegui modules.

The idea is simple. Imagine that the 88 keys of a piano were arranged in a spiral. The lowest note would be near the center, and then as the curve wraps around itself, the keys would line up so that every "C" and every "G#" for example, would lie along the same radial line. All in all there would be 12 different lines or direction radiating out, one for each note on the chromatic scale. When music is visualized in this context, it creates a pleasing geometric pattern that is intimately tied to the music, unlike many other visualization programs.

This program uses WAV files, and as the file plays, it does am FFT and maps the results to the corresponding piano keys. The relative intensity of a particular note is reflected by the brightness of the arc. The color is determined by the position in the stereo mix. I had added some controls to allow different color schemes, but usually, red and blue will be the extremes, and something like white, green, or yellow will represent a note that is in the middle of the mix.

Not being much of a programmer, this code is not very pythonic, nor is it very flexible. It will play mp3 or FLAC, but it does so my running ffmeg first and then creating a WAV file. Not very elegant. *You must have ffmpeg already installed to use this feature.*

What I really wanted this program to do was simply run the FFT and graphics on the fly based on whatever sound signal was present in Windows - that way you could stream music from whatever source and have the music visualization respond in real time. I have found no way to do this. 

I hope someone with more python skills finds this useful and can soup it up. I only ask for acknowledgement and to be alerted to the new code so I can enjoy it too!

Thanks,
hurbenm@gmail.com




