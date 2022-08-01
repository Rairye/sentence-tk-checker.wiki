# Customization

## Detect possible novel abbreviations

The checker detects novel abbreviations by default. This setting can be changed as follows:

```python

w = checker()
w.set_detect_novel_abbr(False)
w.set_detect_novel_abbr(True)

```

## Default abbreviations

Some abbreviations are defined by default. You can obtain a list of them using the following code.

```python

w = checker()
print(w.get_abbre_set())

```

## User-defined abbreviations

Users can define their own abbreviations.

```python

w = checker()
#Add an abbreviation. Returns True if the argument is a string. Otherwise, returns False.
w.add_abbre("mnst.")

#Remove a default abbreviation or user-defined abbreviation. Returns True if the argument is a string and the abbreviation is in the set. Otherwise, returns False.
w.delete_abbre("mnst.")

##Reset the abbreviations to the default values.
w.reset_abbre_set()

```

## Default titles

Some titles are defined by default. You can obtain a list of them using the following code.

```python

w = checker()
print(w.get_title_set())

```

## User-defined titles

Users can define their own titles.

```python

w = checker()
#Add a title. Returns True if the argument is a string. Otherwise, returns False.
w.add_title("dr.")

#Remove a default title or user-defined title. Returns True if the argument is a string and the abbreviation is in the set. Otherwise, returns False.
w.delete_title("dr.")

##Reset the titles to the default values.
w.reset_vowel_set()

```

## Default alphabetic characters, vowels, punctuation characters, sentence-end punctuation characters

```python
w = checker()

#Default alphabetic characters
print(w.get_abc_set())

#Default vowels
print(w.get_vowel_set())

#Default punctuation characters
print(w.get_punctuation_set())

#Default sentence-end punctuation characters
print(w.get_end_punctuation_set())

```

## User-defined alphabetic characters, vowels, punctuation characters, sentence-end punctuation characters

```python
w = checker()

#Add alphabetic character. Returns True if the character is a string with a length of 1. Otherwise, returns False.
w.add_to_abc_set("é"))

#Remove a default or user-defined alphabetic character. Returns True if the argument is a string and the character is in the set. Otherwise, returns False.
w.delete_abc("a")

#Reset the alphabetic characters to the default values.
w.reset_abc_set()

#Add vowel character. Returns True if the character is a string with a length of 1. Otherwise, returns False.
w.add_to_vowel_set("é"))

#Remove a default or user-defined vowel character. Returns True if the argument is a string and the character is in the set. Otherwise, returns False.
w.delete_vowel("e")

#Reset the vowel characters to the default values.
w.reset_vowel_set()

#Add punctuation character. Returns True if the character is a string with a length of 1. Otherwise, returns False.
w.add_to_punctuation_set("：")

#Remove a default or user-defined punctuation character. Returns True if the argument is a string and the character is in the set. Otherwise, returns False.
w.delete_punctuation("(")

#Reset the punctuation characters to the default values.
w.reset_punctuation_set()

#Add sentence-end punctuation character. Returns True if the character is a string with a length of 1. Otherwise, returns False.
w.add_to_end_punctuation_set("？")

#Remove a default or user-defined sentence-end punctuation character. Returns True if the argument is a string and the character is in the set. Otherwise, returns False.
w.delete_end_punctuation(".")

#Reset the sentence-end punctuation characters to the default values.
w.reset_end_punctuation_set()

```

