# Summary of accomplishments, tasks worked on, tasks completed

Built a library of 848 benign samples

Built a model based on the malwares (1000 of them)

The spectrogram methodology was validated

Created a PoC for the app

* Issues encountered and how you addressed them
I had to deal with Python's memory issues. Yeah I did not know they existed. Basically some of the benign files were too big to be processed at once so at first I was trying to chunkify them but then I saw that only about 20 files were so big that they couldn't be processed, so I just removed them from the sample set. 
* Skills acquired or strengthened and lessons learned
I am learning a lot about how different APIs work together
* Thoughts/ideas that may impact the next week of work on your Capstone
I now need to make sure that the model can run on edge without any issues