# experiments


## experiment 1

As with the previous tests...

| service | workers | 
|---|---| 
| entree | 10 |
| extract | 30 |
| fetch | 100 |
| walk | 10 |

(I ignore `pack` and `serve` for these tests, because they do not affect processing throguhput.)

Running the `va-200` set for ~22 minutes. I've put the previous algo values in a `v1` column for comparison

| measure | value (v2) | v1 |
|---|---|---|
| guestbook pages | 18724 | 25650 |
| duration (minutes) | 21 | 14 | 
| overall PPM | 891 | 1832 | 
| entree total jobs | 41196 | 69174 |
| entree JPM | 1961 | 4941 |
| fetch total jobs | 66215 | 135531 |
| fetch JPM | 3153 | 9680 |
| extract total jobs | 4534 | 9797 |
| extract JPM | 215 | 700 |
| walk total jobs | 4482 | 9689 |
| walk JPM | 213 | 692 |

The JPM numbers for individual services are a misnomer. That is a measure of *queue churn*. The previous approach would re-queue `fetch` jobs as soon as they failed the readiness check on the host. Therefore, a *lot* of jobs went back to the queue. Instead, the new approach delays around 100-150ms before putting the job back, which slows down the fetcher on a per-worker basis, but makes us more polite.

In order to get maximum per-domain throughput, I think I need more workers than there are domains. The next test will use 1000 workers, as there are only 200 domains.

The total pages is lower by nearly half. This... could mean the other approach is better, or it could mean that I was being rude to domains. The amount of time I'm backing off (100-150ms) is a tunable parameter; it basically controlls queue churn, but it also controls how fast workers pick up new jobs. I'll try more workers before playing with those numbers.


I still don't understand the `ppm` numbers below (and doubt my calculation?), because we are *not* doing 145 pages per minute on `va.gov`. When run singly, it is absolutely possible to see that the backoff is doing the right thing. So, I need to revisit this calculation/table, and make sure it is right.


|host|host|duration|count|ppm|
|----|----|--------|-----|---|
|www.va.gov|350|00:21:07.120356|3049|145|
|www.cfm.va.gov|694|00:19:55.030638|2224|117|
|news.va.gov|311|00:20:55.487159|1431|71|
|www.hsrd.research.va.gov|481|00:21:02.434328|1397|66|
|department.va.gov|1257|00:21:07.358996|1361|64|
|www.research.va.gov|1027|00:19:53.962248|854|44|
|www.publichealth.va.gov|793|00:21:12.499123|618|29|
|www.mirecc.va.gov|360|00:20:21.335383|608|30|

## experiment 2

I'm going to bump the number of `fetch` workers to 1000.

| service | workers | 
|---|---| 
| entree | 10 |
| extract | 30 |
| fetch | 1000 |
| walk | 10 |

What came out? The stopwatch says roughly 27m.

| measure | value (v3) | v2 | v1 |
|---|---|---|---|
| guestbook pages | 23873 | 18724 | 25650 |
| duration (minutes) | 28 | 21 | 14 | 
| overall PPM | 852 | 891 | 1832 | 
| entree total jobs | 68376 | 41196 | 69174 |
| entree JPM | 2442 | 1961 | 4941 |
| fetch total jobs | 289043 | 66215 | 135531 |
| fetch JPM | 10322 | 3153 | 9680 |
| extract total jobs | 8797 | 4534 | 9797 |
| extract JPM | 314 | 215 | 700 |
| walk total jobs | 8690 | 4482 | 9689 |
| walk JPM | 310 | 213 | 692 |

So, the number of `fetch` processes mostly increased churn, and did not strictly increase the PPM for the overall process. We idd feed `extract` and `walk` faster, but not so much faster that it is stunning. The number 300 JPM for `extract` and `walk`... if I'm pausing 150ms on pages, that is roughly 3 pages per second, but it should be *per domain*. So, with 200 domains, I'd like to see... well, 200 pages every 2 seconds, which then becomes 200*30 = 6000 pages/minute throughput. Extracting 300 pages/minute feels awfully slow.

That said, if we're moving 800 pages/minute total, that... our goal is 25M pages on a regular basis (to start). 

25x10^6 / 8x10^2 = 3x10^4 = 30,000 minutes / 60 = 500 hours = 20 days

There's a possibility we can get to where we need to be with this as-is.

One more, with more extractors/walkers.

## experiment 3

Is there a slowdown later in the pipeline?

| service | workers | 
|---|---| 
| entree | 50 |
| extract | 100 |
| fetch | 400 |
| walk | 100 |

| measure | value (v4) | v3 | v2 | v1 |
|---|---|---|---|---|
| guestbook pages | 20163 | 23873 | 18724 | 25650 |
| duration (minutes) | 20| 28 | 21 | 14 | 
| overall PPM | 1008 | 852 | 891 | 1832 | 
| entree total jobs | 62581 | 68376 | 41196 | 69174 |
| entree JPM | 3129 | 2442 | 1961 | 4941 |
| fetch total jobs | 242156 | 289043 | 66215 | 135531 |
| fetch JPM | 12107 | 10322 | 3153 | 9680 |
| extract total jobs | 6315 | 8797 | 4534 | 9797 |
| extract JPM | 315 | 314 | 215 | 700 |
| walk total jobs | 6229 | 8690 | 4482 | 9689 |
| walk JPM | 311 | 310 | 213 | 692 |

**This is cool.**

OK. So, a significant increase in the number of extract workers did *not* make *any* difference in throughput for `extract`. That makes *no sense*.

Same for `work`. 

|kind|state|count|
|----|-----|-----|
|entree|completed|62581|
|extract|completed|6315|
|extract|running|3|
|fetch|available|13117|
|fetch|completed|242156|
|fetch|retryable|4|
|fetch|running|393|
|pack|available|1|
|pack|completed|25294|
|walk|completed|6229|
|walk|retryable|87|

The `retryable` jobs in `walk` are because I still haven't dealt with empty objects. Ignoring those for now, it seems like `extract` processed everything it could as fast as it could. But, each `fetch` job that completes should yield an `extract` job. The measure there is the `guestbook` page count, which is the number of pages (20,163). The fact that we don't have 20K `extract` jobs through the queue means that we are not keeping up with the rate of fetching.

Or: when we fetch, we enqueue a walk and extract. Fetch also updates the guestbook. So, the guestbook is updated once the content is fetched. That does **not** mean the rest of the pipeline is done. 

So, the time to getting the content through is, it seems, blocked by the rate of extraction. *Why are multiple workers not getting the job done?*

### exploring `extract`

```go
	s3json := kv.NewEmptyS3JSON("fetch",
		util.ToScheme(job.Args.Scheme),
		job.Args.Host,
		job.Args.Path)
	s3json.Load()

	extract(s3json)
```

That's it. That's the heart of `extract`'s worker.

We get a host/path, and extract it. the first thing that happens is a grab from S3. It is then extracted.

OH. I wonder how many of those are PDFs.

```sql
select h.host, count(*) as count, 'pdf' as type
	FROM hosts h, guestbook gb
	where 
		path ILIKE '%pdf'
		AND
		h.id = gb.host
	group by gb.host, h.host
	ORDER BY count DESC
```

|host|count|type|
|----|-----|----|
|www.cfm.va.gov|1345|pdf|
|www.va.gov|605|pdf|
|www.move.va.gov|331|pdf|
|www.research.va.gov|196|pdf|
|www.cem.va.gov|191|pdf|
|www.nutrition.va.gov|174|pdf|
|www.healthquality.va.gov|171|pdf|
|www.prosthetics.va.gov|124|pdf|
|www.hsrd.research.va.gov|102|pdf|
|www.pbm.va.gov|100|pdf|
|www.parkinsons.va.gov|99|pdf|

There are a lot of PDFs in this set of domains. PDFs can be arbitrarily large. 

**IF** the PDFs are the cause, then it would make sense... well, I don't know why `walk` is so slow. That should be enqueued right after `fetch`, and it should be fast. Unless... my `get` from S3 is slow. (Which doesn't make sense to me. Unless I'm just trashing Minio.)

I'm going to try turning off PDF extraction, and see how fast `extract` runs. Running the same experiment again, but with PDF extraction disabled.

## experiment 4

This is with PDF extraction disabled.

| service | workers | 
|---|---| 
| entree | 50 |
| extract | 100 |
| fetch | 400 |
| walk | 100 |

At 13 minutes in, I'm seeing 350 JPM on `extract`. That is not a significant change.

I'm going to try these params:


| service | workers | 
|---|---| 
| entree | 50 |
| extract | 50 |
| fetch | 200 |
| walk | 50 |

and I'm going to run 4x instances of `extract` and 4x instances of `walk`. This is using the `make multi` configuration, where there are multiple services of those types running. If I was seeing 300 JPM on extract before, I should see something closer to 1200 JPM with 4x the number of services. Or, it will help me see if the bottleneck is Minio.

(In production, I'll be hitting the brokered S3. I expect 1. higher network cost, but 2. no issues with concurrent hits. That is, I think S3 can soak a huge number of connections, while my local, singular Minio instance cannot.)

After roughly 12 minutes, I'm pegged at 320 JPM for `extract`. 

320.0000000000000000	

is what comes back. The `sql` floating point ops have been typically floating around... but, this is *pegged* to a limit, as far as I can tell.

Walk is at 308.0666666666666667. There's a few jobs that are failing (small number---same bug), so that is where the 12 are missing per minute...

`fetch` is around 6200 JPM, and `entree` around 4200. So, I've hit a `minio` throughput limit, I think.

### what is `extract` doing?

1. It fetches the K/V object from S3/Minio
2. It gets the key for the `raw` object, and copies that file to the local filesystem
3. The file is loaded into memory as a `goquery` object, and text is extracted
4. A JSON object is created from the extracted content
5. The object is saved to S3
6. A message is enqueued to `pack`

In order of pain:

2, 5, 1, 3, 4, 6

That is, 

1. Saving the file to disk is slow (#2)
2. Saving to S3 is slow (#5)
3. Loading from S3 is slow (#1)
4. Extracting content from the goquery object (#3)
5. ...

I think I'm at a `minio` limit.

## experiment 5

I've used the same parameters as above, but I've now put two `minio` instances at the back of the local stack. And, an `nginx` container to round-robin between them.

Two minutes in, I'm seeing 660 JPM for `extract`. That will probably settle down... but, that sounds *suspiciously* like 2x 320. I think my local S3 configuration was blocking the pipeline throughput.

So, there is an opportunity to improve how `extract` works overall, but there is a cheap way to get more throughput: run more extraction services, and hope that S3 in production scales linearly, because Amazon has a bigger inrfastructure than my local machine.

At roughly 25m in:

|kind|state|count|
|----|-----|-----|
|entree|available|12|
|entree|completed|107914|
|entree|running|1|
|extract|completed|6976|
|extract|running|8|
|fetch|available|14474|
|fetch|completed|164123|
|fetch|retryable|3|
|fetch|running|200|
|pack|completed|26165|
|pack|running|7|
|walk|available|1|
|walk|completed|6895|
|walk|retryable|84|
|walk|running|4|

Good. The "at scale" test is uncovering some things. For example, the `retryable` entries probably want to approach zero. I need a strategy for those.

The throughput drops. I'm around 260 JPM for extract right now. So, it is past the bottleneck. I think.

Hitting 763 JPM overall. Which... hm. As domains complete, this number goes down, until there is only one domain. In the limit, this rate is the rate at which we can fetch a single domain.

I want to do a test where I only have 1 worker of each type in each service for a baseline.

*A long while later...*

|kind|state|count|
|----|-----|-----|
|entree|completed|252208|
|extract|completed|26102|
|fetch|available|21672|
|fetch|completed|999722|
|fetch|retryable|13|
|fetch|running|199|
|pack|completed|112597|
|walk|completed|25895|
|walk|retryable|207|


The `walk` bug needs to be looked into. However, 205 retryable against 25K completed is good. The fact that `fetch` has 13 retryable is odd. 

By the numbers...

| measure | value (v5) | v4 |v3 | v2 | v1 |
|---|---|---|---|---|---|
| guestbook pages | 49645 | 20163 | 23873 | 18724 | 25650 |
| duration (minutes) | 47 | 20| 28 | 21 | 14 | 
| overall PPM | 1056 | 1008 | 852 | 891 | 1832 | 
| entree total jobs | 252733 | 62581 | 68376 | 41196 | 69174 |
| entree JPM | 5521 | 3129 | 2442 | 1961 | 4941 |
| fetch total jobs | 1009510 | 242156 | 289043 | 66215 | 135531 |
| fetch JPM | 22088 | 12107 | 10322 | 3153 | 9680 |
| extract total jobs | 26297 | 6315 | 8797 | 4534 | 9797 |
| extract JPM | 573 | 315 | 314 | 215 | 700 |
| walk total jobs | 26130 | 6229 | 8690 | 4482 | 9689 |
| walk JPM | 580 | 311 | 310 | 213 | 692 |