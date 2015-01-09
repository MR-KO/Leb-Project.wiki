Welcome to the Leb-Project wiki!





#Logbook

##Thursday January 8th
Meeting with Emiel, discussed about our project. Jeroen came up with the general idea to ... TODO: Jeroen: Herp... 
We tried to read the audio .wav files into Methlab, but the format was not accepted. Sjoerd and Kevin tried using Python to read the audio files, whereas Yuri and Jeroen tried to convert the wav files into a format that Methlab does accept.

##Friday January 9th
Yuri and Jeroen succeeded to convert the files into a format that Methlab accepts (original wav format was ima adpcm, converted to unsigned 8-bit integer format using sox: "sox inputfile.wav -e unsigned-integer outputfile.wav". Jeroen then started working on a Methlab function that gets the sum of amplitudes in a given interval or something.

##Thursday January 15th
Second meeting with Emiel.