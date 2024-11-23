I want to see how different numbers of workers impact performance.

# Experiments

1. 10,30,100,10,10
2. 50,50,100,50,10

## 100 `fetch` workers

I set the config to

| service | workers | 
| --- | --- | 
| entree | 10 |
| extract | 30 |
| fetch | 100 |
| walk | 10 |
| pack | 10 |

I then ran

```
run-list.bash va-200.txt
```

which has 200 va.gov domains. 

The polite backoff was set to 2 seconds (meaning, I shouldn't hit any one subdomain more than once every two seconds).

JPM = jobs per minute

| measure | value |
| --- | --- |
| entree JPM | 4941 |
| entree total jobs | 69174 |
| fetch JPM | 9680 |
| fetch total jobs | 135531 |
| extract JPM | 700 |
| extract total jobs | 9797 |
| walk JPM | 692 | 
| walk total jobs | 9689 |

Walk experienced a number of failures -- not *many*, but *some*. This may have to do with a bug that was observed yesterday in the `goquery` parsing. There may be situations where a failed page fetch is creating an empty object in the S3 bucket (?), and then we fetch the empty object and try and parse it. (Or, something.) 

I noted some domains in the VA space that had x509 cert problems; this would account for a crawl that yielded pages that would not fetch. So, some investigation is required. (And, those kinds of errors probably need to be logged in a way that we can use them to investigate, and then inform Federal partners.) 


# SQL

The following SQL was used for generating numbers in the analysis

## entree
```
select (select count(*) from river_job where kind='entree' and state='completed') /
(select extract(minute from (
	select maxf-minf from
		(select max(rj.finalized_at) as maxf, min(rj.finalized_at) as minf from river_job rj
		where kind='entree')))) as entree_jobs_per_minute,
	(select count(*) from river_job where kind='entree' and state='completed') as entree_total
```

## fetch
```
select (select count(*) from river_job where kind='fetch' and state='completed') /
(select extract(minute from (
	select maxf-minf from
		(select max(rj.finalized_at) as maxf, min(rj.finalized_at) as minf from river_job rj
		where kind='fetch')))) as fetch_jobs_per_minute,
	(select count(*) from river_job where kind='fetch' and state='completed') as fetch_total
```

## extract 
```
select (select count(*) from river_job where kind='extract' and state='completed') /
(select extract(minute from (
	select maxf-minf from
		(select max(rj.finalized_at) as maxf, min(rj.finalized_at) as minf from river_job rj
		where kind='extract')))) as extract_jobs_per_minute,
	(select count(*) from river_job where kind='extract' and state='completed') as extract_total
```

## walk
```
select (select count(*) from river_job where kind='walk' and state='completed') /
(select extract(minute from (
	select maxf-minf from
		(select max(rj.finalized_at) as maxf, min(rj.finalized_at) as minf from river_job rj
		where kind='walk')))) as walk_jobs_per_minute,
		(select count(*) from river_job where kind='walk' and state='completed') as walk_total
```
