# experiments



## experiment 5 

I was running a series of tests that I now doubt. I've cut them. First, I think I had some SQL doing the wrong thing in terms of individual domain PPM. I need to write some Python to do the right calculations. (And, I want some over-time graphs/histograms anyway.)

The tests did produce high throughput, which I believe was accurate. That is, with 400 `fetch` workers, I was able to cycle through a lot of content. However, it was 200 domains with hundreds of workers in every service. And, more importantly, *it was a short test*.

Short tests have lots of URLs to fetch. Long tests get into the tail of a site. Or: if you have 200 sites, and many of them are small, you'll finish them (and your overall throughput will look *great*), but the one remaining large site will still fetch at one page every two seconds. The rate-over-time is always 2 pages/second *for a given domain*.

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

## experiment 6

I tried one `entree` worker, one `fetch`, one `extract`, and one `walk`. At 2 seconds/page, I should see 30ppm as my optimal throughput. I saw closer to 12ppm. Why? Some things are PDFs, and are slow to extract. You see the same pages over-and-over, and those take time to walk and process. So, at 1 worker/service, it is slower than optimal, for expected/imaginable reasons. 

This also confirmed that the services were "behaving," especially `entree` and `fetch`.

## experiment 7

| service | workers | 
|---|---| 
| entree | 50 |
| extract | 20 |
| fetch | 100 |
| walk | 20 |

I ran the NIH urls that we have.

This is a more accurate/honest test. It will take around 24 hours. A few things learned.

1. I need to create some kind of error log. This is different than logging to NR or similar. This is where, when pages fail for known reasons, that we log them in a DB for later investigation. I now have a number of points where a page can fail to fetch or extract, and I want to log those.
2. I limited PDFs to 5MB, because I was running out of RAM. With 20 workers, I could get 20 large PDFs at the same time. Of all of the services, `extract` is the most RAM sensitive.

I saw high throughput to start, and am now down to a single URL, which is closing out the last 3000 items in the queue at one item per 2s. It will take around 1500s/60s/m => 25m.

### things to do

1. Create an error log for diagnostics/partner reporting.
2. `pack` at intervals. At this point, I'd like the last domain to have packed every... 10000 pages, or every `n` minutes, or something. This way, we are providing incremental results, since we'll be crawling lots of things all the time.
3. I'm wiping `completed` every three minutes. This is a bit aggressive. But, `completed` ends up filling the queue database, and having millions of rows in that DB by the end of the day is unnecessary. 
