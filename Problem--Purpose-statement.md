# Abstract
Cybersecurity professionals have to deal with constantly evolving technologies. We are still currently riding out the distributed computing breakthrough of the 2010's. Machine Learning is going to define the course of development in the coming decades. Cyber security professionals while are different from traditional developers they ultimately have to make tools for them to use. The best cybersecurity tools utilize latest technologies to enable things that would not be possible otherwise. It henceforth does not make sense to not have a ML focused toolkit specifically designed for cybersecurity professionals. This toolkit is supposed to be an open source project that compiles to a pip package. The idea here is that anyone can download the SWTK pip package and get started with their work. While the standard argument "We're not there yet" still holds true for most things we would want an AI toolkit to do, we will not get there if we don't start now.

# Problem/ Research Statement

Machine Learning as a field is usually taught after data science. Which makes sense considering the way Machine Learning works behind the scenes. Kind of like taking a class on Linux before understanding how to do penetration testing. The thing is that most hackers in the wild can get by not really understanding how Linux works by using toolkits developed by other hackers. Afterall, if it's just a toolkit, how hard can you really make it ? If someone who does not understand Linux can learn to hack, why can't someone who does not understand data science learn to use Machine Learning?

It is not like the tech overlords at AWS and Azure have been asleep on the Machine Learning hype train. They both have low code solutions for designing and deploying ML models in production at scale. This solution still however is beyond the reach of a cybersecurity professional. We cannot rely on the cloud for running daily operation scripts.

# Purpose Statement

The goal of this project is to empower script kiddies with the power of Machine Learning. SWTK.py would allow anyone to utilize both supervised and unsupervised models designed for specific tasks in a bash friendly environment. The current list of tasks :

Anomaly Detection : Identify the Anomalous Lines

Malicious Detection: Identify maliciousness of input

     through StringSifter ([GitHub - mandiant/stringsifter: A machine learning tool that ranks strings based on their relevance for malware analysis.](https://github.com/mandiant/stringsifter)) and [GitHub - mandiant/flare-floss: FLARE Obfuscated String Solver - Automatically extract obfuscated strings from malware.](https://github.com/mandiant/flare-floss) AND [GitHub - jackaduma/SecBERT: pretrained BERT model for cyber security text, learned CyberSecurity Knowledge](https://github.com/jackaduma/SecBERT)

This project will allow the script kiddies to be able to utilize Machine Learning tools with magic. The project is ideated to grow as the community around Cybersecurity and Machine Learning grows.

An important part of the project will be to create a toolkit to deal with a GNS3 environment to generate the logs needed to test the anomaly and malicious activity detection.