## performance

One step at a time.

### the simplest approach: minimal optimization / baseline

```
create table searchable_content (
  rowid bigint primary key generated always as identity,
  domain64 bigint not null,
  path text not null,
  tag text default 'p' not null,
  content text not null,
  fts tsvector generated always as (to_tsvector('english', content)) STORED
);
```

This is the simplest possible approach we can take: one content table, that can be filtered on the `domain64` value.

Then, inserting ~5GB of content into the table:

```
with data as 
	(
		select domain64, path, tag, content
		from raw_content
	)
insert into searchable_content (domain64, path, tag, content)
select * from data;
```

This provides a collection of content from many domains, including NASA. There's no optimization (other than pre-computing the `tsvector`), and no filtering.

Copying the data takes around 20m. 1.3M rows.

Working with a query that looks for `moon landing` against the NASA blogs...

```
@set query='(moon | moon:*) & (landing | land:*)'
@set d64_start=x'0100008700000100'::bigint
@set d64_end=x'0100008700000200'::bigint

explain (ANALYZE, COSTS, VERBOSE, BUFFERS, FORMAT JSON) 
select 
  to_hex(domain64), 
  path, 
  ts_rank_cd(fts, query) AS rank,
  ts_headline('english', sc.content, query, 'MaxFragments=3, MaxWords=7, MinWords=3') as Snippet
from searchable_content sc, 
	to_tsquery('english', :query) query
where 
  domain64 >= :d64_start
  and 
  domain64 < :d64_end
  and 
  fts @@ query
order by rank desc
limit 10
;
```

which runs as

![image](https://github.com/user-attachments/assets/60b6007c-74b9-4fc9-a531-d12516bfcc4d)

#### adding indexes

 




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
* multilingual: https://peterullrich.com/complete-guide-to-full-text-search-with-postgres-and-ecto
* postgres explain visualizer: https://github.com/AlexTatiyants/pev
* a good overview of postgres fts: https://remimercier.com/postgresql-full-text-search-for-beginners/

