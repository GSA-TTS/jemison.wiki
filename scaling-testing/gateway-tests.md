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