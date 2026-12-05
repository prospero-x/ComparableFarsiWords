# Comparable Farsi Words
Use this library to lexicographically sort Farsi words.

## Example usage is in `example/example.py`

From the project root, run:
```bash
python -m example.example
```

## Explanation

### The Problem
If I start an interactive python shell in my terminal, I can print out the Unicode value for every character in the Farsi alphabet. Note: this was done using macOS 10.12.6, using the "Persian - Standard" Keyboard, and Python 3.6.

```diff
  line 1
- line 2
  line 3
```
As you can see, using Mac's "Persian Standard" Keyboard, when I iterate over Farsi alphabet in order, I get out-of-order Unicode values. So, what's going on?

### Background
The Farsi alphabet has 32 characters, 26 of which are shared with the Arabic alphabet. Due to this overlap, there is no Unicode Block dedicated to Farsi characters. Instead, when a Farsi keyboard is used on a computer, the OS binds the keys of the keyboard to the Arabic Unicode Block `U+0600 - U+06FF`, which contains characters used in Arabic, Pashto, Farsi, and Urdu.

For more information:
-  Unicode Overview: https://en.wikipedia.org/wiki/Unicode
-  Arabic Unicode Block: https://www.unicode.org/charts/PDF/U0600.pdf

### The Arabic Unicode Block

In the Arabic Unicode Block, the Arabic alphabet is assigned, in order, to values at the beginning of the block. Farsi characters which are not part of the Arabic alphabet are assigned to numbers AFTER the Arabic alphabet. The chart looks something like this:

| Unicode Value | Character | Description |
|:-:|:-:|:-:|
| U+0627 |ا | "alif", first letter of the Arabic alphabet, used in both Arabic and Farsi |
|...|...|...|
|...|...|(entire Arabic alphabet, in order)|
|...|...|...|
| U+064A |ي | "yaa", the final letter of the Arabic alphabet, used only in Arabic |
|...|...|...|
| U+067E |پ| "pe", used only in Farsi |
| U+0686 |چ| "che", used only in Farsi |
| U+0698 |ژ| "zhe", used only in Farsi |
| U+06AF |گ| "gaf", used only in Farsi |

This explains the sporadic assignments of Unicode Values to Farsi characters. When a Farsi character is **shared by Arabic**, it can be represented using an Arabic character, which has a value at the lower-end of the Arabic Unicode Block. On the other hand, when a Farsi character is **not used in Arabic**, a Unicode value from the upper-end of the Arabic Unicode Block must be used.

Therefore, Unicode values of Farsi Characters cannot be relied on to establish
order between the characters. Hence why I made this project.

## Developer
#### Format standardizer:
```bash
python -m pip install flake8
```
You should regularly execute `flake8` from the root of this project. Specific flake rules to ignore are specified in `setup.cfg`

#### Runnning the Tests
To run the tests, execute `$ pytest` from the project root.