# Customization

## Detect possible novel abbreviations

The checker detects novel abbreviations by default. This setting can be changed as follows:

```python

w = checker()
w.set_detect_novel_abbr(False)
w.set_detect_novel_abbr(True)

```

## Defined abbreviations

Some abbreviations are defined by default. You can obtain a list of them using the following code.

```python

w = checker()
print(w.get_abbre_set())

```
