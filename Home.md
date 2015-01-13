Welcome to the Leb-Project wiki!





#Logbook

##Thursday January 8th
Meeting with Emiel, discussed about our project. Jeroen came up with the general idea to ... TODO: Jeroen: Herp... 
We tried to read the audio .wav files into Methlab, but the format was not accepted. Sjoerd and Kevin tried using Python to read the audio files, whereas Yuri and Jeroen tried to convert the wav files into a format that Methlab does accept.

##Friday January 9th
Yuri and Jeroen succeeded to convert the files into a format that Methlab accepts (original wav format was ima adpcm, converted to unsigned 8-bit integer format using sox: "sox inputfile.wav -b 8 -r 8k -e unsigned-integer outputfile.wav". Jeroen then started working on a Methlab function that gets the sum of amplitudes in a given interval or something.

##Monday January 12th
Sjoerd and Kevin wrote Matlab code to read the converted data into Methlab, Yuri and Jeroen worked on a classifier.

##Tuesday January 13th
Finalized writing code for analyzing the data files (and made some plots of the data using an interval of 10 minutes in which the amplitudes are averaged). Made a small presentation for tomorrow to present our progress. We decided to trim 1 minute of the start and end of the files to compensate for the speech at the beginning, and the possible collection of the mic at the end. Data is now trimmed, and we are now ready to run naive bayes on the data.

##Thursday January 15th
Second meeting with Emiel.