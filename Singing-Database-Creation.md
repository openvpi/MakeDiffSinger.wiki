# Derived from [SVS Singing Voice Database - Tutorial](https://docs.google.com/document/d/1uMsepxbdUW65PfIWL1pt2OM6ZKa5ybTTJOpZ733Ht6s/view), by [PixPrucer](https://twitter.com/PixPrucer)

_Last revision: 16.05.2024_

EDITOR NOTE: Cursive text with brackets _(like this)_ stands for a placeholder topic and needs to be expanded upon.

## Database Planning

Before starting a singing database production, it's recommended to consider what you want the model to perform. What kind of voice or vocal techniques do you intend the model to replicate, what languages do you want it to produce? DiffSinger, like any Machine Learning algorithm, tries optimising the model to reproduce the input closely. It can't outperform the data it's been trained on, hence it's important to include necessary coverage cases in the database beforehand. You should note your data plans for later reference during the production of the singing database.

_(folder structuring)_

Pick out songs you already know. Filter through them and remove ones that are too difficult for you to sing, or have primarily adlibs (contain little vocals or lyrics). Be sure to skip any repeating sections. DiffSinger needs diverse and varied data to learn well. Singing an identical section twice or thrice won’t be as beneficial to the model (unless sung with a different key or tempo).

_CAUTION: Regarding copyright, singing copyrighted songs for the database falls under [fair use](https://en.wikipedia.org/wiki/Fair_use#U.S._fair_use_factors). It is safe to include copyrighted material in your database to some degree. This though, only applies provided the performance is used for nonprofit (or) research. Wish to release the database containing copyrighted material publicly (or share commercially) will require you to write an appropriate licence._

## Recording

Obtaining singing samples is a crucial step in making a database. When recording, make sure the samples are only dry vocals. Any foreign sounds can potentially confuse the model and influence it to produce bad results.  
It has also been found that excessive reverb can negatively impact the model. Ensure your environment is curated and has minimal sound reflections.  

The WAV files should be saved in `44.1kHz 16bit mono` format in their respective folders.

## Labelling

Once you’ve collected the singing samples, you must label them with time-phoneme annotations. This can be done using one of the following software: 
* [vLabeler](https://vlabeler.com/)
* [wavesurfer](https://sourceforge.net/projects/wavesurfer/)
* [Audacity](https://www.audacityteam.org/)

This is the tricky part, as you need to accurately transcribe which phoneme is pronounced in time. Labelling is the "programming" of your voice database. In other words, the model's functionality depends on the way you configure it.

The software primarily used for this task by the community is vLabeler. You can read how to use it in detail on their official site.

_(expand on the labelling here, needs visuals)_

_(what phonetics to use, in reference to OPU DIFFS phonemisers)_

## Format Conversion

_(using [uta's database converter](https://github.com/UtaUtaUtau/nnsvs-db-converter))_

After this step, the database is ready to train.

## Further Reading

_(editing samples, how various effects affect the output model)_

_(sofa/labelmakr - speeding up labelling using forced alignment)_

_(variance vs. speakers - encoding emotion/dynamic in the database)_

_(slurcutter - pitch prediction training preparation)_