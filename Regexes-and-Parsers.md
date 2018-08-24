# Small collection of regexes and other neat things useful with making parsers.


## Regexes:
Useful for testing: [Regex101](https://regex101.com/)

Remove any space between words, even new lines: `(^\W*|\W*$)`

Match anything except specific words: `^((?!badword1|badword2).)*$`