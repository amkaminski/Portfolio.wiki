# Phrase Segmentation Project

Detecting punctuation in audio is a difficult task. Speech-to-Text technology is effective and accessible for free, the caveat is that punctuation is not as readily detectable yet it is increasingly in demand as people wish to continue to write hands free (https://www.theverge.com/2020/2/7/21127852/google-speech-voice-to-text-ai-punctuation). I believe that this will become more and more in demand as the technology applications are recognized- court stenography, formal meeting transcription and other areas where posterity on the spoken word relies on its written form.

## The Process
Determining where precisely a sentence ends programmatically is not exact but can be approximate. Over the summer (2020) I developed a function to insert periods as sentence breaks (_add_punctuation_function.py_) based off of data from another script (_mobydick_phrase_endings.py_). 

The phrase endings data set was determined by using NLTK ([Natural Language Tool Kit](https://www.nltk.org/) developed at Stanford). I applied the word distinction (_tokenizing_) feature of NLTK to Moby Dick, the most modern built-in resource in the NLTK Corpus. With the phrase endings program I extracted the most frequent word-type pairings at the end of each sentence in Moby Dick (see _phrase_endings.PNG_). 

I examined the data set, took the 6 most frequent phrase endings and used them in the _add_punctuation_function.py_ to insert punctuation into verbal communication. The result had **60%** accurately punctuated sentences.

