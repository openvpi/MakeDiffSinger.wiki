# Phonemes
While labeling and using your Diffsinger model, phonemes are undoubtedly one of the most important things. 

It is advised to only use ASCII characters and avoid special characters like "{" and "@" within phoneme names. However, other than `+` and `-`, there are no restrictions on what characters or combination of characters (excluding any including spaces) can be used at the time of writing.

However, there are already several phonemizers for Diffsinger in existence. Using a novel system in which every phoneme is represented by a number would mean that every USTx you make in OpenUtau would require changing the name of every note.

## Remapping Phonemes using the Dict File
If possible, please add to this section explaining if it is feasible to remap a model so that it can work with default phonemizers. Especially if it can be set to work differently with different phonemizers.

## Existing Phonetic Systems
While you can make your own system and phonemizers, it is advisable to stick with what is known to work. The following are the phonemes used for each phonemizer and where to download it if it does not come default with OpenUtau.

Phonemes outside of the scope of each phonemizer can be added to add extra language capabilities without issues.

If a phoneme used by the phonemizer is not within the model, an error will occur.

### English
> Download: OpenUtau default
>> Phonemes: [Arpabet Phonemes](https://en.wikipedia.org/wiki/ARPABET)

### Japanese
> Download: OpenUtau Default
>> Phonemes: [Synth V Japanese Phonemes](https://manual.synthv.info/phonemes/#__tabbed_1_3)