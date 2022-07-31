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


