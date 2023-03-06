# An overview of the Sprint objectives

The goals of this sprint included rewriting the spectrogram generation script in a faster language. Creating the final endpoint for malign/benign detection. Evaluating the newer model.

## Your final progress against these objectives

I was able to learn  Rust and create a tool that will generate a spectrogram off of any file. This program is only 30 lines long but took me all of February and some of March to make because I had to learn what Rust is and how it works.

## Any goals or objectives that were unmet

I was working on building the proof of concept into the SWTK tool. I was able to do that but as usual compatibility is hard to test or prove. The model currently is not as correct as we'd wan't it to be.

## A hands-on demonstration/presentation that shows how you met these objectives

[[spec2.png - spectrum - Visual Studio Code 2023-03-05 20-19-25.mp4 - Google Drive](https://drive.google.com/file/d/18P49U0SDB2GwCfnQ5z0dzorh92Ki_sD-/view?usp=sharing)](https://drive.google.com/file/d/18P49U0SDB2GwCfnQ5z0dzorh92Ki_sD-/view?usp=sharing)

## Lastly, discuss any adjustments you will make to your project based on this sprint

There are a bunch of changes that needs to be made. Essentially the project got pushed back 2 weeks because of Rust. The model will have to be conjured in the next sprint. It will be cutting a little too close to the date of the ITS conference which is tougher said than done. The ChatML language needs to be used to create the training and test data of the ChatGPT API.