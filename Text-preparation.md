If we're going down the FTS route in Postgres, it is looking like we need to slim the corpus.

Searching all of NASA yields search times that are around 3-5 seconds. This is not acceptable for RT/FTS (real-time, full-text search).

... *Postgres does most of this...*

But, still, there must be a way to optimize this.

* The GIN index isn't enough straight out of the box. We end up with a lot of *long* documents. Can those be trimmed? Cleaned?

## preparing the text

### Filter non-words

There are a lot of things that get mangled with URLs and paths. Those could be cleaned up/removed.

### long, non-words

Anything over 12 characters might be a candidate for removal. (Or, pick a length *N*.)

### map/replace

It is unlikely that we have abbreviations... acroynms, maybe, but probably not things like "LOL"

### contractions

plain language suggests we should have contractions. so, expanding those (or, removing them outright) for search prep might be a good idea.

### text normalization

getting rid of diacritics so we reduce down to ASCII might be a good step?

```
normalized_text = unicodedata.normalize('NFKD', text).encode('ASCII', 'ignore').decode('utf-8')
```

### whitespace removal

collapse all whitespace.

norm = ' '.join(text.split(' '))

### remove URLs

```
def remove_url(text):
    return re.sub(r"(https|http)?:\S*", "", text)
```

### trim to 200 lexemes?

what happens if we throw out long tsvectors?


## references

* https://medium.com/@gourav.didwania/step-1-a-comprehensive-guide-to-text-cleaning-36ae5077f15
* https://b-greve.gitbook.io/beginners-guide-to-clean-data/text-mining-problems/special-characters
* https://www.analyticsvidhya.com/blog/2022/01/text-cleaning-methods-in-nlp/

