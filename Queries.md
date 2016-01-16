#Queries

##Query1

###Query1a
####raw
#####Hive
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_region_name_en
     , var_cnt
     , geo_sample_cnt
     , (var_cnt / (2 * geo_sample_cnt)) as var_frequency
FROM
(
SELECT f_chr
     , f_pos
     , f_alt
     , geo_region_name_en
     , SUM(genotype_val) as var_cnt
     , geo_sample_cnt
    --  , (var_cnt / (2 * geo_sample_cnt)) as var_frequency
FROM (SELECT DISTINCT f_chr
                    , f_pos
                    , f_alt
                    , f_sample_id
                    , f_geo_id
                    , if(f_genotype='1/1',2,1) as genotype_val 
      FROM fact_new_orc_partitioned) fact_new_orc_partitioned
JOIN dim_geography ON f_geo_id = geo_id 
JOIN (
      SELECT  geo_region_name_en as grn
            , COUNT(DISTINCT f_sample_id) as geo_sample_cnt
      FROM fact_new_orc_partitioned JOIN dim_geography ON f_geo_id = geo_id
      GROUP BY geo_region_name_en) geo_sample_cnt 
ON geo_region_name_en = grn
GROUP BY f_chr, f_pos, f_alt, geo_region_name_en, geo_sample_cnt
LIMIT 10
) dummy;
```
#####SparkSQL
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_region_name_en
     , var_cnt
     , geo_sample_cnt
     , (var_cnt / (2 * geo_sample_cnt)) as var_frequency
FROM
(
SELECT f_chr
     , f_pos
     , f_alt
     , geo_region_name_en
     , SUM(genotype_val) as var_cnt
     , geo_sample_cnt
    --  , (var_cnt / (2 * geo_sample_cnt)) as var_frequency
FROM (SELECT DISTINCT f_chr
                    , f_pos
                    , f_alt
                    , f_sample_id
                    , f_geo_id
                    , if(f_genotype='1/1',2,1) as genotype_val 
      FROM fact_new_orc_partitioned) fact_new_orc_partitioned
JOIN dim_geography ON f_geo_id = geo_id 
JOIN (
      SELECT  geo_region_name_en as grn
            , COUNT(DISTINCT f_sample_id) as geo_sample_cnt
      FROM fact_new_orc_partitioned JOIN dim_geography ON f_geo_id = geo_id
      GROUP BY geo_region_name_en) geo_sample_cnt 
ON geo_region_name_en = grn
GROUP BY f_chr, f_pos, f_alt, geo_region_name_en, geo_sample_cnt
LIMIT 10
) dummy;
```
#####Presto
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_region_name_en
     , var_cnt
     , geo_sample_cnt
     , (cast (var_cnt as double) / (2 * geo_sample_cnt)) as var_frequency
FROM
(
SELECT f_chr
     , f_pos
     , f_alt
     , geo_region_name_en
     , SUM(genotype_val) as var_cnt
     , geo_sample_cnt
FROM (SELECT DISTINCT f_chr
                    , f_pos
                    , f_alt
                    , f_sample_id
                    , f_geo_id
                    , if(f_genotype='1/1',2,1) as genotype_val 
      FROM fact_new_orc_partitioned) fact_new_orc_partitioned
JOIN dim_geography ON f_geo_id = geo_id 
JOIN (
      SELECT  geo_region_name_en as grn
            , COUNT(DISTINCT f_sample_id) as geo_sample_cnt
      FROM fact_new_orc_partitioned JOIN dim_geography ON f_geo_id = geo_id
      GROUP BY geo_region_name_en) geo_sample_cnt 
ON geo_region_name_en = grn
GROUP BY f_chr, f_pos, f_alt, geo_region_name_en, geo_sample_cnt
LIMIT 10
) dummy;
```

####aggr
#####Hive
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_region_name_en
     , var_cnt
     , f_region_total_samples
     , (var_cnt / (2 * f_region_total_samples)) as var_frequency
FROM
(
SELECT  f_chr
     , f_pos
     , f_alt
     , geo_region_id
     , SUM(genotype_val * f_cnt_alter) as var_cnt
     , f_region_total_samples
     FROM
     (SELECT DISTINCT f_chr
                    , f_pos
                    , f_alt
                    , f_d_id
                    , f_geo_id
                    , geo_region_id
                    , if(f_genotype='1/1',2,1) as genotype_val
                    , f_cnt_alter
                    , f_region_total_samples
      FROM fact_agg_genotypes_counts) t
GROUP BY f_chr, f_pos, f_alt, geo_region_id, f_region_total_samples
) dummy
LEFT JOIN (SELECT DISTINCT geo_region_id, geo_region_name_en 
           FROM dim_geography) d 
ON d.geo_region_id = dummy.geo_region_id
LIMIT 10;
```
#####SparkSQL
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_region_name_en
     , var_cnt
     , f_region_total_samples
     , (var_cnt / (2 * f_region_total_samples)) as var_frequency
FROM
(
SELECT  f_chr
     , f_pos
     , f_alt
     , geo_region_id
     , SUM(genotype_val * f_cnt_alter) as var_cnt
     , f_region_total_samples
     FROM
     (SELECT DISTINCT f_chr
                    , f_pos
                    , f_alt
                    , f_d_id
                    , f_geo_id
                    , geo_region_id
                    , if(f_genotype='1/1',2,1) as genotype_val
                    , f_cnt_alter
                    , f_region_total_samples
      FROM fact_agg_genotypes_counts) t
GROUP BY f_chr, f_pos, f_alt, geo_region_id, f_region_total_samples
) dummy
LEFT JOIN (SELECT DISTINCT geo_region_id, geo_region_name_en 
           FROM dim_geography) d 
ON d.geo_region_id = dummy.geo_region_id
LIMIT 10;
```
#####Presto
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_region_name_en
     , var_cnt
     , f_region_total_samples
     , (cast (var_cnt as double) / (2 * f_region_total_samples)) as var_frequency
FROM
(
SELECT  f_chr
     , f_pos
     , f_alt
     , geo_region_id
     , SUM(genotype_val * f_cnt_alter) as var_cnt
     , f_region_total_samples
     FROM
     (SELECT DISTINCT f_chr
                    , f_pos
                    , f_alt
                    , f_d_id
                    , f_geo_id
                    , geo_region_id
                    , if(f_genotype='1/1',2,1) as genotype_val
                    , f_cnt_alter
                    , f_region_total_samples
      FROM fact_agg_genotypes_counts_orc_partitioned) t
GROUP BY f_chr, f_pos, f_alt, geo_region_id, f_region_total_samples
) dummy
LEFT JOIN (SELECT DISTINCT geo_region_id, geo_region_name_en 
           FROM dim_geography) d 
ON d.geo_region_id = dummy.geo_region_id
LIMIT 10;
```
#####MonetDB
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_region_name_en
     , var_cnt
     , f_region_total_samples
     , (var_cnt / (2 * f_region_total_samples)) as var_frequency
FROM
(
SELECT  f_chr
     , f_pos
     , f_alt
     , geo_region_id
     , SUM(genotype_val * f_cnt_alter) as var_cnt
     , f_region_total_samples
     FROM
     (SELECT DISTINCT f_chr
                    , f_pos
                    , f_alt
                    , f_d_id
                    , f_geo_id
                    , geo_region_id
                    , case when f_genotype='1/1' THEN 2 ELSE 1 end as genotype_val
                    , f_cnt_alter
                    , f_region_total_samples
      FROM dwh.fact_agg_genotypes_counts) t
GROUP BY f_chr, f_pos, f_alt, geo_region_id, f_region_total_samples
) dummy
LEFT JOIN (SELECT DISTINCT geo_region_id, geo_region_name_en 
           FROM dwh.dim_geography) d 
ON d.geo_region_id = dummy.geo_region_id
LIMIT 10;
```
####aggr+denorm
#####Hive
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_region_name_en
     , var_cnt
     , f_region_total_samples
     , (var_cnt / (2 * f_region_total_samples)) as var_frequency
FROM
(
SELECT  f_chr
     , f_pos
     , f_alt
     , geo_region_name_en
     , SUM(genotype_val * f_cnt_alter) as var_cnt
     , f_region_total_samples
     FROM
     (SELECT DISTINCT f_chr
                    , f_pos
                    , f_alt
                    , f_d_id
                    , f_geo_id
                    , geo_region_name_en
                    , if(f_genotype='1/1',2,1) as genotype_val
                    , f_cnt_alter
                    , f_region_total_samples
      FROM fact_agg_genotypes_counts_dims) t
GROUP BY f_chr, f_pos, f_alt, geo_region_name_en, f_region_total_samples
) dummy
LIMIT 10;
```
#####SparkSQL
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_region_name_en
     , var_cnt
     , f_region_total_samples
     , (var_cnt / (2 * f_region_total_samples)) as var_frequency
FROM
(
SELECT  f_chr
     , f_pos
     , f_alt
     , geo_region_name_en
     , SUM(genotype_val * f_cnt_alter) as var_cnt
     , f_region_total_samples
     FROM
     (SELECT DISTINCT f_chr
                    , f_pos
                    , f_alt
                    , f_d_id
                    , f_geo_id
                    , geo_region_name_en
                    , if(f_genotype='1/1',2,1) as genotype_val
                    , f_cnt_alter
                    , f_region_total_samples
      FROM fact_agg_genotypes_counts_dims) t
GROUP BY f_chr, f_pos, f_alt, geo_region_name_en, f_region_total_samples
) dummy
LIMIT 10;
```
#####Presto
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_region_name_en
     , var_cnt
     , f_region_total_samples
     , (cast (var_cnt as double) / (2 * f_region_total_samples)) as var_frequency
FROM
(
SELECT  f_chr
     , f_pos
     , f_alt
     , geo_region_name_en
     , SUM(genotype_val * f_cnt_alter) as var_cnt
     , f_region_total_samples
     FROM
     (SELECT DISTINCT f_chr
                    , f_pos
                    , f_alt
                    , f_d_id
                    , f_geo_id
                    , geo_region_name_en
                    , if(f_genotype='1/1',2,1) as genotype_val
                    , f_cnt_alter
                    , f_region_total_samples
      FROM fact_agg_genotypes_counts_dims_pq) t
GROUP BY f_chr, f_pos, f_alt, geo_region_name_en, f_region_total_samples
) dummy
LIMIT 10;
```
#####MonetDB
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_region_name_en
     , var_cnt
     , f_region_total_samples
     , (cast (var_cnt as double) / (2 * f_region_total_samples)) as var_frequency
FROM
(
SELECT  f_chr
     , f_pos
     , f_alt
     , geo_region_name_en
     , SUM(genotype_val * f_cnt_alter) as var_cnt
     , f_region_total_samples
     FROM
     (SELECT DISTINCT f_chr
                    , f_pos
                    , f_alt
                    , f_d_id
                    , f_geo_id
                    , geo_region_name_en
                    , case when f_genotype='1/1'THEN 2 else 1 end as genotype_val
                    , f_cnt_alter
                    , f_region_total_samples
      FROM dwh.fact_agg_genotypes_counts_dims) t
GROUP BY f_chr, f_pos, f_alt, geo_region_name_en, f_region_total_samples
) dummy
LIMIT 10;
```
######Kylin
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_region_name_en
     , var_cnt
     , f_region_total_samples
     , (cast (var_cnt as double) / (2 * f_region_total_samples)) as var_frequency
FROM
(
SELECT  f_chr
     , f_pos
     , f_alt
     , geo_region_name_en
     , SUM(genotype_val * f_cnt_alter) as var_cnt
     , min(f_region_total_samples) as f_region_total_samples
     FROM(
SELECT                f_chr
                    , f_pos
                    , f_alt
                    , geo_region_name_en
                    , case when f_genotype='1/1'THEN 2 else 1 end as genotype_val
                    , min(f_cnt_alter) as f_cnt_alter
                    , min(f_region_total_samples) as f_region_total_samples
      FROM fact_agg_genotypes_counts_dims_orc 
      --where f_chr='chrY' and f_pos=9306244 and f_alt='A'
      group by f_chr,f_pos,f_alt,geo_region_name_en,case when f_genotype='1/1'THEN 2 else 1 end) sq
    group by f_chr,f_pos,f_alt,geo_region_name_en ) sq2
LIMIT 10;
```


###Query1b
####raw
#####Hive
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_country_name_en
     , var_cnt
     , geo_sample_cnt
     , (var_cnt / (2 * geo_sample_cnt)) as var_frequency
FROM
(
SELECT f_chr
     , f_pos
     , f_alt
     , geo_country_name_en
     , SUM(genotype_val) as var_cnt
     , geo_sample_cnt
    --  , (var_cnt / (2 * geo_sample_cnt)) as var_frequency
FROM (SELECT DISTINCT f_chr
                    , f_pos
                    , f_alt
                    , f_sample_id
                    , f_geo_id
                    , if(f_genotype='1/1',2,1) as genotype_val 
      FROM fact_new_orc_partitioned) fact_new_orc_partitioned
JOIN dim_geography ON f_geo_id = geo_id 
JOIN (
      SELECT  geo_country_name_en as grn
            , COUNT(DISTINCT f_sample_id) as geo_sample_cnt
      FROM fact_new_orc_partitioned JOIN dim_geography ON f_geo_id = geo_id
      GROUP BY geo_country_name_en) geo_sample_cnt 
ON geo_country_name_en = grn
GROUP BY f_chr, f_pos, f_alt, geo_country_name_en, geo_sample_cnt
LIMIT 10;
```
#####SparkSQL
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_country_name_en
     , var_cnt
     , geo_sample_cnt
     , (var_cnt / (2 * geo_sample_cnt)) as var_frequency
FROM
(
SELECT f_chr
     , f_pos
     , f_alt
     , geo_country_name_en
     , SUM(genotype_val) as var_cnt
     , geo_sample_cnt
    --  , (var_cnt / (2 * geo_sample_cnt)) as var_frequency
FROM (SELECT DISTINCT f_chr
                    , f_pos
                    , f_alt
                    , f_sample_id
                    , f_geo_id
                    , if(f_genotype='1/1',2,1) as genotype_val 
      FROM fact_new_orc_partitioned) fact_new_orc_partitioned
JOIN dim_geography ON f_geo_id = geo_id 
JOIN (
      SELECT  geo_country_name_en as grn
            , COUNT(DISTINCT f_sample_id) as geo_sample_cnt
      FROM fact_new_orc_partitioned JOIN dim_geography ON f_geo_id = geo_id
      GROUP BY geo_country_name_en) geo_sample_cnt 
ON geo_country_name_en = grn
GROUP BY f_chr, f_pos, f_alt, geo_country_name_en, geo_sample_cnt
LIMIT 10;
```
#####Presto
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_country_name_en
     , var_cnt
     , geo_sample_cnt
     , (cast (var_cnt as double) / (2 * geo_sample_cnt)) as var_frequency
FROM
(
SELECT f_chr
     , f_pos
     , f_alt
     , geo_country_name_en
     , SUM(genotype_val) as var_cnt
     , geo_sample_cnt
FROM (SELECT DISTINCT f_chr
                    , f_pos
                    , f_alt
                    , f_sample_id
                    , f_geo_id
                    , if(f_genotype='1/1',2,1) as genotype_val 
      FROM fact_new_orc_partitioned) fact_new_orc_partitioned
JOIN dim_geography ON f_geo_id = geo_id 
JOIN (
      SELECT  geo_country_name_en as grn
            , COUNT(DISTINCT f_sample_id) as geo_sample_cnt
      FROM fact_new_orc_partitioned JOIN dim_geography ON f_geo_id = geo_id
      GROUP BY geo_country_name_en) geo_sample_cnt 
ON geo_country_name_en = grn
GROUP BY f_chr, f_pos, f_alt, geo_country_name_en, geo_sample_cnt
LIMIT 10
) dummy;
```

####aggr
#####Hive
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_country_name_en
     , var_cnt
     , geo_sample_cnt
     , (var_cnt / (2 * geo_sample_cnt)) as var_frequency
FROM
(
SELECT f_chr
     , f_pos
     , f_alt
     , geo_country_name_en
     , SUM(genotype_val * f_cnt_alter) as var_cnt
     , f_country_total_samples as geo_sample_cnt
FROM (SELECT DISTINCT f_chr
                    , f_pos
                    , f_alt
                    , f_geo_id
                    , f_d_id
                    , f_country_total_samples
                    , f_cnt_alter
                    , if(f_genotype='1/1',2,1) as genotype_val 
      FROM fact_agg_genotypes_counts) fact_orc_optimized2
JOIN dim_geography ON f_geo_id = geo_id
GROUP BY f_chr, f_pos, f_alt, geo_country_name_en, f_country_total_samples
LIMIT 10
) dummy;
```
#####SparkSQL
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_country_name_en
     , var_cnt
     , geo_sample_cnt
     , (var_cnt / (2 * geo_sample_cnt)) as var_frequency
FROM
(
SELECT f_chr
     , f_pos
     , f_alt
     , geo_country_name_en
     , SUM(genotype_val * f_cnt_alter) as var_cnt
     , f_country_total_samples as geo_sample_cnt
FROM (SELECT DISTINCT f_chr
                    , f_pos
                    , f_alt
                    , f_geo_id
                    , f_d_id
                    , f_country_total_samples
                    , f_cnt_alter
                    , if(f_genotype='1/1',2,1) as genotype_val 
      FROM fact_agg_genotypes_counts) fact_orc_optimized2
JOIN dim_geography ON f_geo_id = geo_id
GROUP BY f_chr, f_pos, f_alt, geo_country_name_en, f_country_total_samples
LIMIT 10
) dummy;
```
#####Presto
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_country_name_en
     , var_cnt
     , geo_sample_cnt
     , (cast (var_cnt as double) / (2 * geo_sample_cnt)) as var_frequency
FROM
(
SELECT f_chr
     , f_pos
     , f_alt
     , geo_country_name_en
     , SUM(genotype_val * f_cnt_alter) as var_cnt
     , f_country_total_samples as geo_sample_cnt
FROM (SELECT DISTINCT f_chr
                    , f_pos
                    , f_alt
                    , f_geo_id
                    , f_d_id
                    , f_country_total_samples
                    , f_cnt_alter
                    , if(f_genotype='1/1',2,1) as genotype_val 
      FROM fact_agg_genotypes_counts) fact_orc_optimized2
JOIN dim_geography ON f_geo_id = geo_id
GROUP BY f_chr, f_pos, f_alt, geo_country_name_en, f_country_total_samples
LIMIT 10
) dummy;
```
#####MonetDB
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_country_name_en
     , SUM(genotype_val * f_cnt_alter) as var_cnt
     , f_country_total_samples as geo_sample_cnt
FROM (SELECT DISTINCT f_chr
                    , f_pos
                    , f_alt
                    , f_geo_id
                    , f_d_id
                    , f_country_total_samples
                    , f_cnt_alter
                    , CASE WHEN f_genotype='1/1' THEN 2 ELSE 1 END as genotype_val 
      FROM dwh.fact_agg_genotypes_counts) fact_orc_optimized2
JOIN dwh.dim_geography ON f_geo_id = geo_id
GROUP BY f_chr, f_pos, f_alt, geo_country_name_en, f_country_total_samples) dummy
LIMIT 10;
```

####aggr+denorm
#####Hive
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_country_name_en
     , var_cnt
     , geo_sample_cnt
     , (var_cnt / (2 * geo_sample_cnt)) as var_frequency
FROM
(
SELECT f_chr
     , f_pos
     , f_alt
     , geo_country_name_en
     , SUM(genotype_val * f_cnt_alter) as var_cnt
     , f_country_total_samples as geo_sample_cnt
    --  , (var_cnt / (2 * geo_sample_cnt)) as var_frequency
FROM (SELECT DISTINCT f_chr
                    , f_pos
                    , f_alt
                    , f_geo_id
                    , f_d_id
                    , f_country_total_samples
                    , geo_country_name_en
                    , f_cnt_alter
                    , if(f_genotype='1/1',2,1) as genotype_val 
      FROM fact_agg_genotypes_counts_dims) fact_orc_optimized2 
GROUP BY f_chr, f_pos, f_alt, geo_country_name_en, f_country_total_samples
LIMIT 10
) dummy;
```
#####SparkSQL
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_country_name_en
     , var_cnt
     , geo_sample_cnt
     , (var_cnt / (2 * geo_sample_cnt)) as var_frequency
FROM
(
SELECT f_chr
     , f_pos
     , f_alt
     , geo_country_name_en
     , SUM(genotype_val * f_cnt_alter) as var_cnt
     , f_country_total_samples as geo_sample_cnt
    --  , (var_cnt / (2 * geo_sample_cnt)) as var_frequency
FROM (SELECT DISTINCT f_chr
                    , f_pos
                    , f_alt
                    , f_geo_id
                    , f_d_id
                    , f_country_total_samples
                    , geo_country_name_en
                    , f_cnt_alter
                    , if(f_genotype='1/1',2,1) as genotype_val 
      FROM fact_agg_genotypes_counts_dims) fact_orc_optimized2 
GROUP BY f_chr, f_pos, f_alt, geo_country_name_en, f_country_total_samples
LIMIT 10
) dummy;
```
#####Presto
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_country_name_en
     , var_cnt
     , geo_sample_cnt
     , (cast (var_cnt as double) / (2 * geo_sample_cnt)) as var_frequency
FROM
(
SELECT f_chr
     , f_pos
     , f_alt
     , geo_country_name_en
     , SUM(genotype_val * f_cnt_alter) as var_cnt
     , f_country_total_samples as geo_sample_cnt
FROM (SELECT DISTINCT f_chr
                    , f_pos
                    , f_alt
                    , f_geo_id
                    , f_d_id
                    , f_country_total_samples
                    , geo_country_name_en
                    , f_cnt_alter
                    , if(f_genotype='1/1',2,1) as genotype_val 
      FROM fact_agg_genotypes_counts_dims) fact_orc_optimized2 
GROUP BY f_chr, f_pos, f_alt, geo_country_name_en, f_country_total_samples
LIMIT 10
) dummy;
```
#####MonetDB
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_country_name_en
     , SUM(genotype_val * f_cnt_alter) as var_cnt
     , f_country_total_samples as geo_sample_cnt
FROM (SELECT DISTINCT f_chr
                    , f_pos
                    , f_alt
                    , f_geo_id
                    , f_d_id
                    , f_country_total_samples
                    , f_cnt_alter
                    , CASE WHEN f_genotype='1/1' THEN 2 ELSE 1 END as genotype_val 
      FROM dwh.fact_agg_genotypes_counts) fact_orc_optimized2
JOIN dwh.dim_geography ON f_geo_id = geo_id
GROUP BY f_chr, f_pos, f_alt, geo_country_name_en, f_country_total_samples
LIMIT 10;
```
######Kylin
```sql
SELECT f_chr
     , f_pos
     , f_alt
     , geo_country_name_en
     , var_cnt
     , f_country_total_samples
     , (cast (var_cnt as double) / (2 * f_country_total_samples)) as var_frequency
FROM
(
SELECT  f_chr
     , f_pos
     , f_alt
     , geo_country_name_en
     , SUM(genotype_val * f_cnt_alter) as var_cnt
     , min(f_country_total_samples) as f_country_total_samples
     FROM(
SELECT                f_chr
                    , f_pos
                    , f_alt
                    , geo_country_name_en
                    , case when f_genotype='1/1'THEN 2 else 1 end as genotype_val
                    , min(f_cnt_alter) as f_cnt_alter
                    , min(f_country_total_samples) as f_country_total_samples
      FROM fact_agg_genotypes_counts_dims_orc 
      --where f_chr='chrY' and f_pos=9306244 and f_alt='A'
      group by f_chr,f_pos,f_alt,geo_country_name_en,case when f_genotype='1/1'THEN 2 else 1 end) sq
    group by f_chr,f_pos,f_alt,geo_country_name_en ) sq2
LIMIT 10;
```
##Query2

###Query2a
####raw
#####Hive
#####SparkSQL
#####Presto

####aggr
#####Hive
#####SparkSQL
#####Presto
#####MonetDB

####aggr+denorm
#####Hive
#####SparkSQL
#####Presto
#####MonetDB
######Kylin


###Query2b
####raw
#####Hive
#####SparkSQL
#####Presto

####aggr
#####Hive
#####SparkSQL
#####Presto
#####MonetDB

####aggr+denorm
#####Hive
#####SparkSQL
#####Presto
#####MonetDB
######Kylin



##Query3

###Query3a
####raw
#####Hive
#####SparkSQL
#####Presto

####aggr
#####Hive
#####SparkSQL
#####Presto
#####MonetDB

####aggr+denorm
#####Hive
#####SparkSQL
#####Presto
#####MonetDB
######Kylin


###Query3b
####raw
#####Hive
#####SparkSQL
#####Presto

####aggr
#####Hive
#####SparkSQL
#####Presto
#####MonetDB

####aggr+denorm
#####Hive
#####SparkSQL
#####Presto
#####MonetDB
######Kylin


##Query4

###Query4a
####raw
#####Hive
#####SparkSQL
#####Presto

####aggr
#####Hive
#####SparkSQL
#####Presto
#####MonetDB

####aggr+denorm
#####Hive
#####SparkSQL
#####Presto
#####MonetDB
######Kylin


###Query4b
####raw
#####Hive
#####SparkSQL
#####Presto

####aggr
#####Hive
#####SparkSQL
#####Presto
#####MonetDB

####aggr+denorm
#####Hive
#####SparkSQL
#####Presto
#####MonetDB
######Kylin