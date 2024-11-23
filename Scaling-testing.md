I want to see how different numbers of workers impact performance.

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

| measure | value | 
| entree jobs per minute | 4941 |
| entree total jobs | 69174 |
| fetch jobs per minute | 9680 |
| total fetch jobs | 135531 |
| 


### SQL

#### entree
```
select (select count(*) from river_job where kind='entree' and state='completed') /
(select extract(minute from (
	select maxf-minf from
		(select max(rj.finalized_at) as maxf, min(rj.finalized_at) as minf from river_job rj
		where kind='entree')))) as entree_jobs_per_minute,
	(select count(*) from river_job where kind='entree' and state='completed') as entree_total
```

#### fetch
```
select (select count(*) from river_job where kind='fetch' and state='completed') /
(select extract(minute from (
	select maxf-minf from
		(select max(rj.finalized_at) as maxf, min(rj.finalized_at) as minf from river_job rj
		where kind='fetch')))) as fetch_jobs_per_minute,
	(select count(*) from river_job where kind='fetch' and state='completed') as fetch_total
```

#### extract 
```
select (select count(*) from river_job where kind='extract' and state='completed') /
(select extract(minute from (
	select maxf-minf from
		(select max(rj.finalized_at) as maxf, min(rj.finalized_at) as minf from river_job rj
		where kind='extract')))) as extract_jobs_per_minute,
	(select count(*) from river_job where kind='extract' and state='completed') as extract_total
```

#### walk
```
select (select count(*) from river_job where kind='walk' and state='completed') /
(select extract(minute from (
	select maxf-minf from
		(select max(rj.finalized_at) as maxf, min(rj.finalized_at) as minf from river_job rj
		where kind='walk')))) as walk_jobs_per_minute,
		(select count(*) from river_job where kind='walk' and state='completed') as walk_total
```
