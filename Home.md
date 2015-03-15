# Duolingo Programming Challenge

## Notes

* This code was developed with python version `2.7.6`
* All unicode support is automatic
  Tested on English, French, German and Spanish
* To change the dictionary file, please specify dictionary_filename = 'dictionary_file.txt'
  in global. en.txt(english) dictionary is provided
* The dictionary files were taken from a scrabble game and it's found
  in https://github.com/atebits/Words and was more complete than the
  the /usr/share/dict/words and for not depending on a unix system


## Pre requisites

As pre requisites you need

* python '2.x`

## Word Recognition

* A word is defined as a non whitespaces string with no heading or trailing punctuations, but may contain punctuations in the middle. (e.g He's is considered as one word)
* All whitespaces are considered as delimiters. A delimiter contains at least one whitespace.
* the followings taken from string.punctuation in python are considered punctuations by the program and are ignored: !"#$%&\'()*+,-./:;<=>?@[\\]^_`{|}~ (e.g grade("He is a student.", "He's a student.")) result:(False, None, []) ,Hes is in english dictionary)


## Unicode Support

* The programme supports both byte and unicode format string. For unicode format, please specify the input string as u"string"
* The dictionary vacabularies are read with utf-8 decoding
* For string regular expression pattern match, it's specified with unicode flag


## Usage

```
python

>>> from grade import *
>>> result = grade(correct_answer,student_answer)
>>> print result
[correct, blame, highlights]
```

Example:

```
>>> from grade import *
>>> result = grade("That is my house.", "This is your house!")
>>> print result
(False, None, [])
```
