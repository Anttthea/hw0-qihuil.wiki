# Duolingo Programming Challenge

## Notes

* this code was developed with python version `2.6.7`
* with python `>= 2.0` all unicode support is automatic
  only language that each letter in the language could be represented
  as single unicode is supported, or else there may be deviations in highlight
  locations of words depending on the number of the unicodes for representing
  a character in that language. Tested on English, French, German and Spanish
* to change the dictionary file, please specify dictionary_filename = 'dictionary_file.txt'
  in global. en.txt(english), fr.txt(French), de.txt(German) and es.txt(Spanish)
  dictionaries are provided.
* the dictionary files were taken from a scrabble game and its found
  in https://github.com/atebits/Words and was more complete than the
  the /usr/share/dict/words and for not depending on a unix system
* the followings taken from string.punctuation in python are considered punctuations by the program and are ignored: !"#$%&\'()*+,-./:;<=>?@[\\]^_`{|}~ (e.g grade("He is a student.", "He's a student.")) result:(False, 'missing', [((3, 5), (5, 5))]) )

## Pre requisites

As pre requisites you need

* python `>= 2.0`


## Usage

```
python

>>> from grades import *
>>> grade(correct_answer,student_answer)
```

Example:

```
>>> from grades import *
>>> grade("That is my house.", "This is your house!")
