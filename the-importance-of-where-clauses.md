# **The importance of WHERE clauses…**

## BLUF

I was seeing 200-2000ms query resolution on a corpus of \~1M documents. I now believe it was because I was constructing my queries incorrectly. It is possible to optimize common word queries to bring everything into \~20ms range.

Or:

**The performance of our search queries, and the relevance of our results, will *not* be determined by the technology serving the search. It will be determined by our ability to structure our data to provide relevant, timely results.**

[https://github.com/jadudm/exploring-fts-query-performance](https://github.com/jadudm/exploring-fts-query-performance) 

## Background

I have been working with a table that looks like this:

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

This is a naive table, in many regards. 

* The `domain64` is a way to represent domains and subdomains as an integer. Think of it as being  like an IP or network address.  
* `path` is the path portion of the webpage URL  
* `tag` is where the content was extracted from (e.g. `div`, `p`, `td`, etc.)  
* The `content` is the text of the HTML element  
* `fts` is the Postgres word vector for that content, stemmed and whatnot.

I have been testing queries that look like `moon & landing`. (For NASA, these are pretty common terms.) But, I want repeatable data for us to test against, without having to do work like extracting it from the existing system, or throwing it into GDrive.

To start getting some repeatable data, I looked to the Common Crawl ([https://commoncrawl.org/](https://commoncrawl.org/)). This lets me pull web page content without having to crawl it, and quickly process it into a table for testing. (Repo link: [https://github.com/jadudm/exploring-fts-query-performance](https://github.com/jadudm/exploring-fts-query-performance))

## Test 1

I pulled \~750K records from the common crawl, and loaded them into my naive table. I then wrote this function:

```
create type query_timing as (query text, timing float);
CREATE OR REPLACE FUNCTION t1(qp text) RETURNS query_timing
AS $$
DECLARE total TEXT;
	retval query_timing;
BEGIN
   EXPLAIN (ANALYZE, TIMING, FORMAT JSON) into total
	select
		domain64,
		path,
		ts_rank(fts, query, 1) AS rank
	from
		searchable_content,
		to_tsquery('english', qp) query
	order by rank desc
	limit 10;
	select qp into retval.query;
	select ((total::jsonb)-> 0 -> 'Execution Time') 
into retval.timing;
	RETURN retval ;
END;
$$  LANGUAGE plpgsql;
```

This function produces a results record that looks like this:

| query | timing |
| :---- | :---- |
| privacy | 2213.076 |
| privacy & page | 2253.817 |
| privacy & page & administrator | 2279.024 |
| privacy & page & administrator & information | 2312.908 |
| privacy & page & administrator & information & october | 2321.865 |

Every one of these queries is using words that are considered extremely common in the corpus. So, words like `privacy` and `administrator` are showing up in anywhere from 10K to 500K documents. This represents a “worst case” query scenario. None of our terms particularly resolve/reduce the query space.

I was reasonably sad. That is, I was seeing \~2s query resolution. I’ve seen this in previous experiments, too. However, it was the attempt to make this more standardized… the creation of a test function, for example, that illustrated something important:

**All the values are the same**.

Not exactly the same, but *why would every query take 2.3 seconds?*

Because I was doing it wrong.

| To be clear: I was doing this wrong weeks ago, too. I was testing on smaller data, and didn’t run a sequence of tests like those above. As a result, I never saw the pattern. |
| :---- |

## Test 2

I modified the test function:

```
CREATE OR REPLACE FUNCTION t1(qp text) RETURNS query_timing
AS $$
DECLARE total TEXT;
	retval query_timing;
BEGIN
   EXPLAIN (ANALYZE, TIMING, FORMAT JSON) into total
	select
		domain64,
		path,
		ts_rank(fts, query, 1) AS rank
	from
		searchable_content,
		to_tsquery('english', qp) query
	where
		fts @@ query
	order by rank desc
	limit 10;
	select qp into retval.query;
	select ((total::jsonb)-> 0 -> 'Execution Time') into retval.timing;
	RETURN retval ;
END;
$$  LANGUAGE plpgsql;
```

The change was a `WHERE` clause. That’s it. It turns out, my test functions were all… running a select against the entire table, and then sorting it. I added a where clause to actually run my query against the indexed full-text search column.

This explains why all of my previous attempts at indexing didn’t yield any improvements. I was always returning the entire table.

This yielded results like:

| query | timing |
| :---- | :---- |
| privacy | 3069.723 |
| privacy & page | 713.043 |
| privacy & page & administrator | 218.611 |
| privacy & page & administrator & information | 201.767 |
| privacy & page & administrator & information & october | 53.265 |

 Now the results vary. That’s a win. Some are slower than before. (That doesn’t quite make sense, but…) 

For example, a search for `privacy` takes 3s. Why? Because it finds 500K results, and then tries to rank order them. (But what was it doing before that it was faster? Perhaps it was because there was no query, so there was no search. Therefore, the returning of *more* results was *faster*, but we spent all the time on searching. I’ll have to look at the `EXPLAIN`…)

Note:

* This is not NASA data. It’s common crawl data.   
* I wrote a script to extract common words. So, the queries like `privacy`, `privacy & page`, and so on are all queries that are based on the most common words in the corpus I downloaded.

This use of common words lets me see a “worst case” scenario. It’s like searching for “moon” or “probe” in the NASA data.

What we can see is a single-common-word-query (SCWQ?) takes 3 seconds to resolve against the dataset. That’s because it is pulling a large number of pages, then ranking them. This is Jim’s point about Postgres: it is expensive to rank large numbers of results. 

However, notice how the query time drops off as we add resolution:

3000ms \-\> 710 \-\> 220 \-\> 200 \-\> 50ms

More search terms reduce the search space, and therefore speed up the query.

This Stack Overflow comment says it better than I can:

| Quite often the slow search query is useless, which means optimizing it is a waste of time. If there are 24037 records matching "cancer" then searching on this single term will never return relevant results to the user. Therefore it is pointless to sort by relevance. What could be more useful would be a bunch of heuristics, for example: if the user enters only one search term, display most recent articles about this term (fast) and maybe offer a list of keywords often related to this term. Then, switch to "ORDER BY rank" only when the user enters enough search keywords to produce a meaningful rank. This way you can implement a search that is not just faster, but also more useful. Maybe you will say, "but if I type a single word into google I get relevant results\!" and... yes, of course, but that's because google knows everything you do, it always has context, and if you don't enter extra search terms, it will do it for you. |
| :---- |
| [https://stackoverflow.com/a/66269809](https://stackoverflow.com/a/66269809) |

I’m going to come back to this later. However, it is why I think we should *not* throw a new database/search technology at our problems. The issue is *not* Postgres vs. OpenSearch. It is instead “are we doing the right thing when a user gives us a query?”

### **Reducing the space of common words**

I wrote a script to find the common words in the corpus. I pulled the top 100\. They were words like `usd`, `view`, `simulator`, and so forth. However, each word appeared *many* times. For example, `simulator` appeared 10K times in the dataset. `contact`, 500K. 

For each word, I found 1000 documents containing that word. I then created a table called `common`, and mapped (word \-\> rowid). This way, given a common word, I could get back 1000 row ids from the `searchable_content` table that contain that word.

Now, I wrote a function like this:

```
CREATE OR REPLACE FUNCTION t3(qp text, common_word text) RETURNS query_timing
AS $$
DECLARE
	total TEXT;
	retval query_timing;
	subset_ids record;
BEGIN
	-- select rowid into subset_ids from common where word = common_word;
	if exists(select rowid from common where word = common_word)
	then
	    EXPLAIN (ANALYZE, TIMING, FORMAT JSON) into total
		select
			domain64,
			path,
			ts_rank(fts, query, 1) AS rank
		from
			searchable_content,
			to_tsquery('english', qp) query
		where
			rowid in (select rowid from common where word = common_word)
			and
			fts @@ query
		order by rank desc
		limit 10;
		select qp into retval.query;
		select ((total::jsonb)-> 0 -> 'Execution Time') into retval.timing;
		RETURN retval;
	else
	    EXPLAIN (ANALYZE, TIMING, FORMAT JSON) into total
		select
			domain64,
			path,
			ts_rank(fts, query, 1) AS rank
		from
			searchable_content,
			to_tsquery('english', qp) query
		where
			fts @@ query
		order by rank desc
		limit 10;
		select qp into retval.query;
		select ((total::jsonb)-> 0 -> 'Execution Time') into retval.timing;
		RETURN retval;

	end if;
END;
$$  LANGUAGE plpgsql;
```

What matters here is that I first asked a question:

*Does the query contain a common word?* 

*If so, limit the search we do to a subset of 1000 rows that contain that common word.*

*If the query does not contain a common word, then run it against the entire corpus.*

To be clear: this is **not** *exactly* how we would do this in production. It illustrates a point, however. When I run my test functions:

| query | timing (ms) |
| :---- | :---- |
| privacy | 3095.745 |
| privacy & page | 715.892 |
| privacy & page & administrator | 215.921 |
| privacy & page & administrator & information | 200.113 |
| privacy & page & administrator & information & october | 54.769 |
| privacy | 24.626 |
| privacy & page | 16.843 |
| privacy & page & administrator | 12.395 |
| privacy & page & administrator & information | 12.171 |
| privacy & page & administrator & information & october | 15.061 |
| privacy | 3078.79 |
| privacy & page | 711.581 |
| privacy & page & administrator | 217.72 |
| privacy & page & administrator & information | 201.886 |
| privacy & page & administrator & information & october | 55.253 |

The first five results (pink) show us what happens when we run the query against the entire corpus. These are test function `t1()` from before.

The next five results (green) show us what happens when we check if a term from the query is in the “common word” table (function `t3()`). When it is, we grab those row IDs, and then run our full-text search against only those rows. As a result, we get a query that is in the 10-20ms range, consistently/always. We might be able to optimize this further by 1\) reducing the number of rows we search, or 2\) caching the search results at the DB layer, or 3\) any number of other techniques.

The third set of results shows us the `else` in the PL/pgSQL function, which looks exactly like the base case in pink. 

## Summary

Queries that involve common words against a corpus are expensive. If we do no pre-processing, then rank-ordering will be expensive. It will also be *useless* to rank order these results, because the words appear in *so many documents*.

Adding more words—even more common words—rapidly reduces the search space. As a result, in a set of 750K documents, we see that Postgres FTS rapidly comes down in query time. Three or more common words guarantee that we’re going to end up with sub-200ms query times on a corpus of \~1M documents.

If we *pre-compute* features that we know about (e.g. common words), we can reduce the space in advance, and as a result, improve performance by a factor of 10 or more. We can, through judicious precomputation, provide a guarantee of constant-time results below some upper bound. In this case, with roughly 1M documents, and a pre-computation of 1000 documents for each common word, we can guarantee a sub-20ms response time.

In short: **the performance of our search queries, and the relevance of our results, will *not* be determined by the technology serving the search. It will be determined by our ability to structure our data to provide relevant, timely results.**

## Increasing `n`

With 950K entries… using some different query parameters, because the data is slightly different. (Although, it should be the same as a baseline… so, I’ll rerun with the params above. I’m not sure the common words will be the same… those are computed, and might not be deterministic enough for true benchmarking.)

The data is “different” in as much as I re-downloaded some, and expanded the set. It should be somewhat deterministic, though, so consider these differences mostly because of the query change, not fundamental changes to the underlying data structures or content.

| query | timing (ms) |
| :---- | :---- |
| service | 3741.141 |
| service & research | 933.28 |
| service & research & information | 768.625 |
| service & research & information & woman | 85.697 |
| service & research & information & woman & people | 80.24 |

The baseline, again, demonstrates a similar reduction as we increase specificity. In this case, `service` returns around 400K rows. 

And, if we use common words to look up a subset:

| query | timing (ms) |
| :---- | :---- |
| service | 3757.792 |
| service & research | 954.511 |
| service & research & information | 753.836 |
| service & research & information & woman | 85.02 |
| service & research & information & woman & people | 79.58 |
| service | 21.869 |
| service & research | 18.46 |
| service & research & information | 16.841 |
| service & research & information & woman | 16.574 |
| service & research & information & woman & people | 13.47 |

we see \~20ms for a query.

At 1.2M documents:

| query | timing (ms) |
| :---- | :---- |
| service | 6033.675 |
| service & research | 1280.532 |
| service & research & information | 975.308 |
| service & research & information & woman | 115.293 |
| service & research & information & woman & people | 115.595 |
| service | 22.954 |
| service & research | 19.638 |
| service & research & information | 18.245 |
| service & research & information & woman | 20.063 |
| service & research & information & woman & people | 18.171 |

The top half of the table shows that as the number of documents goes up, the query time will go up. That is, against 1.2M documents, what was a 3s query (at \~750K docs) is now a 6s query.

At 1.5M docs, it’s a 7.3s baseline query, and the optimized portion remains constant at \~20ms.

At 1.8M docs, it’s an 8.2s baseline query, and the cost of the subquery is growing:

| query | timing (ms) |
| :---- | :---- |
| service | 22.229 |
| service & research | 19.315 |
| service & research & information | 18.409 |
| service & research & information & woman | 30.396 |
| service & research & information & woman & people | 24.925 |

Again, no optimization has (yet) been performed. The queries are being run while data is still being loaded. Green seems consistent, blue seems to be growing in cost? This could be because the index has not been rebuilt, but the table size has more than doubled.

Of course… these are values in milliseconds, so an increase from 20ms to 30ms is not (strictly) a source of concern.	

(When it is done, we’ll `ANALYZE`  and `REINDEX` and see if that changes anything. Probably not substantially.) What is consistent is that using a pre-computed subset for common queries yields fast/consistent results, even as we approach doubling the table size.

Analyze/Reindex time: 

Start time	Sun Jan 12 18:33:55 EST 2025

Finish time	Sun Jan 12 19:09:37 EST 2025

[Vacuum time](https://stackoverflow.com/questions/37261697/how-to-efficiently-vacuum-analyze-tables-in-postgres):

Start time	Mon Jan 13 07:30:20 EST 2025

Finish time	Mon Jan 13 08:20:08 EST 2025

### **Are these authentic?**

NASA will likely be around 1-2M rows. However, we’re able to do some things to optimize, like use partitions to separate out different domains. (This was a primary reason for the `domain64` value: it lets us partition tables on subdomains pretty trivially.) 

### **Prioritization, relevance**

We’ll have to ultimately think about *relevance*.

If we know the common words, we can pre-compute the (say) a set of 500-5000 pages that contain those words, so we can do a quick query. However, if the word appears in 100K pages, that means we’re capturing roughly 5% of the dataset. 

We cannot *a priori* determine, from *one* common term which 5% are relevant in light of adding a later, *second* term.

If we want to precompute common term combinations (order does not matter)...

```
(define (fact n)
  (if (zero? n)
      1
      (* n (fact (sub1 n)))))
;; nCk
(define (comb n k)
  (/ (fact n)
     (* (fact k)
        (fact (- n k)))))
```

| Common terms (n) | Set size (n) | Total |
| :---- | :---- | :---- |
| 100 | 2 | 4950 |
| 100 | 3 | 161700 |
| 50 | 2 | 1225 |
| 50 | 3 | 19600 |
| 50 | 4 | 230300 |

We could pre-compute not only the 100 common terms, but the most common 4950 pairs from that set. It might become prohibitive to pre-compute combinations of size 3\.

To be clear, the performance optimization above pre-computes a set of 1000 rows for each of the top 100 common terms by doing a 

`select rowid from searchable_content where fts @@ term`

We could expand that to 

`select rowid from searchable_content where fts @@ term1 and fts @@ term2`

but, we would need to have reason to believe that this pre-computation was worth the space, time, and developer attention that it would take to develop.

(Also, there are a limit to how many jobs we can run at any one time / overnight. And, running jobs costs RAM. So, we have to allocate RAM to our application space in order to run overnight jobs.)

### **A pile of strategies**

We will want to develop a pile of potential optimization strategies to improve relevance, and start thinking about them. That does not mean we write code… it means we start doing research with our partners and determine which make sense to them. (Some do not need discussion—for example, we know how caching works.) 

1. **Cache**. We have a cache in front of us.   
2. **Cache**. We could cache at the application layer, in a targeted manner. This, however, costs application RAM, and that is precious.  
   1. Ultimately, caching is a way of saying “we give up on optimizing the solution space.” When you believe your algorithms are optimal, and you’re getting hammered by users, you cache because you decide to trade space for time, and it is better build a lookup table of query `->` result mappings than to try and improve the performance of the `->` any further.  
3. **Dynamically pre-compute**. On an (hourly, daily) basis, we could keep track of what queries are “hot,” and use those to build pre-computation tables like those demonstrated here. In this way, we could say “this is a common/hot term,” and build a lookup table for that term or terms. (LUTs are a common algorithmic performance improvement mechanism.)  
4. **Prefer fresh content**. If appropriate, we could prefer fresher content. This is a policy decision that would want to be developed in concert with our partners. Should we do this? Do we need to make this a configuration option on a per-domain basis? (Are there domains that have no notion of freshness?)  
5. **Use user behavior**. Once we know how our users are using the search engine (clicking through), we can use that data to guide results. By expanding and updating our `guestbook` table (which tracks what URLs we’ve crawled, and when), we could track how often users have clicked on a given path for a given domain. Then, when searching that space, we could `ORDER BY` that column, and prioritize domains that see more traffic. Unlike ordering ranking (which is a dynamic computation), we can easily index and filter on such a column, making it possible to return results in the (say) 1000 top pages on a domain.   
6. **Use oracles**. We could use DAP (or, Google Analytics) to inform our own search. Below is an excerpt from some of the DAP data, showing the number of page views on page paths under the `va.gov` domain space. This is an “oracle,” or an outside source of knowledge, the provenance we cannot guess or imagine. By using this data, we would “know” what Google sees as important. Pulling this on a daily (or bi-weekly, or weekly) basis could allow us to build lookup tables informed by this outside oracle.

| page\_title | domain | pagePath | pageviews |
| :---- | :---- | :---- | :---- |
| VA.gov Home | Veterans Affairs | www.va.gov | / | 16546640 |
| Home \- My HealtheVet \- My HealtheVet | www.myhealth.va.gov | /mhv-portal-web/home | 7495778 |
| Auth | Veterans Affairs | www.va.gov | /auth/login/callback | 6787192 |
| My VA | Veterans Affairs | www.va.gov | /my-va/ | 6229543 |
| Login Page | Veterans Affairs | www.va.gov | /sign-in/ | 5082583 |
| Sign in or create an account | Veterans Affairs | www.va.gov | /sign-in/ | 3879226 |

