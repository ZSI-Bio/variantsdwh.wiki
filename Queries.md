#Queries

[Query 1a](#query1a)

[Query 1b](#query1b)

[Query 2a](#query2a)

[Query 2b](#query2b)

[Query 3a](#query3a)

[Query 3b](#query3b)

[Query 4a](#query4a)

[Query 4b](#query4b)

[Query 5](#query5)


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
```sql
SELECT gp_trans_id
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , cast(SUM(if(f_genotype='1/1',2,1)) as double) / (2*s_cnt) as var_frequency
               , f_ensembl_gp_id
          FROM fact_new_pq
          LEFT JOIN (
                    SELECT  COUNT(DISTINCT f_sample_id) as s_cnt 
                    FROM fact_new_pq) sam_cnt  ON 1 = 1
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_v_id, s_cnt, f_ensembl_gp_id) var_freq 
ON f_ensembl_gp_id=gp_id
LEFT JOIN dim_variant_predictions ON v_id=f_v_id
WHERE var_frequency <= 0.01 and v_fathmm_pred = 'D'
GROUP BY gp_trans_id
LIMIT 10;
```
#####SparkSQL
```sql
SELECT gp_trans_id
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , cast(SUM(if(f_genotype='1/1',2,1)) as double) / (2*s_cnt) as var_frequency
               , f_ensembl_gp_id
          FROM fact_new_pq
          LEFT JOIN (
                    SELECT  COUNT(DISTINCT f_sample_id) as s_cnt 
                    FROM fact_new_pq) sam_cnt  ON 1 = 1
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_v_id, s_cnt, f_ensembl_gp_id) var_freq 
ON f_ensembl_gp_id=gp_id
LEFT JOIN dim_variant_predictions ON v_id=f_v_id
WHERE var_frequency <= 0.01 and v_fathmm_pred = 'D'
GROUP BY gp_trans_id
LIMIT 10;
```
#####Presto
```sql
SELECT gp_trans_id
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , cast(SUM(if(f_genotype='1/1',2,1)) as double) / (2*s_cnt) as var_frequency
               , f_ensembl_gp_id
          FROM fact_new_pq
          LEFT JOIN (
                    SELECT  COUNT(DISTINCT f_sample_id) as s_cnt 
                    FROM fact_new_pq) sam_cnt  ON 1 = 1
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_v_id, s_cnt, f_ensembl_gp_id) var_freq 
ON f_ensembl_gp_id=gp_id
LEFT JOIN dim_variant_predictions ON v_id=f_v_id
WHERE var_frequency <= 0.01 and v_fathmm_pred = 'D'
GROUP BY gp_trans_id
LIMIT 10;
```
####aggr
#####Hive
```sql
SELECT gp_trans_id
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , (cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples)) as var_frequency
               , f_ensembl_gp_id
          FROM fact_agg_genotypes_counts_pq
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_ensembl_gp_id, f_v_id, f_total_samples
          ) var_freq
ON f_ensembl_gp_id=gp_id
LEFT JOIN dim_variant_predictions ON f_v_id = v_id
WHERE var_frequency <= 0.01 and v_fathmm_pred = 'D'
GROUP BY gp_trans_id
LIMIT 10;
```
#####SparkSQL
```sql
SELECT gp_trans_id
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , (cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples)) as var_frequency
               , f_ensembl_gp_id
          FROM fact_agg_genotypes_counts_pq
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_ensembl_gp_id, f_v_id, f_total_samples
          ) var_freq
ON f_ensembl_gp_id=gp_id
LEFT JOIN dim_variant_predictions ON f_v_id = v_id
WHERE var_frequency <= 0.01 and v_fathmm_pred = 'D'
GROUP BY gp_trans_id
LIMIT 10;
```
#####Presto
```sql
SELECT gp_trans_id
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , (cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples)) as var_frequency
               , f_ensembl_gp_id
          FROM fact_agg_genotypes_counts_pq
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_ensembl_gp_id, f_v_id, f_total_samples
          ) var_freq
ON f_ensembl_gp_id=gp_id
LEFT JOIN dim_variant_predictions ON f_v_id = v_id
WHERE var_frequency <= 0.01 and v_fathmm_pred = 'D'
GROUP BY gp_trans_id
LIMIT 10;
```
#####MonetDB
```sql
SELECT gp_trans_id
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dwh.dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , (cast(SUM((CASE WHEN f_genotype='1/1' THEN 2 ELSE 1 END) * f_cnt_alter) as double) / (2 * f_total_samples)) as var_frequency
               , f_ensembl_gp_id
          FROM dwh.fact_agg_genotypes_counts
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_ensembl_gp_id, f_v_id, f_total_samples
          ) var_freq
ON f_ensembl_gp_id=gp_id
LEFT JOIN dwh.dim_variant_predictions ON f_v_id = v_id
WHERE var_frequency <= 0.01 and v_fathmm_pred = 'D'
GROUP BY gp_trans_id
LIMIT 10;
```
####aggr+denorm
#####Hive
```sql
SELECT gp_trans_id
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM (
SELECT f_chr
     , f_pos
     , f_alt
     , f_variant_name
     , gp_trans_id
     , cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples) as var_frequency
FROM fact_agg_genotypes_counts_dims_orc
WHERE v_fathmm_pred = 'D' and f_ensembl_gp_id IS NOT NULL
GROUP BY f_chr, f_pos, f_alt, f_variant_name, gp_trans_id, f_total_samples
) t
WHERE var_frequency <= 0.01
GROUP BY gp_trans_id
LIMIT 10;
```
#####SparkSQL
```sql
SELECT gp_trans_id
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM (
SELECT f_chr
     , f_pos
     , f_alt
     , f_variant_name
     , gp_trans_id
     , cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples) as var_frequency
FROM fact_agg_genotypes_counts_dims_orc
WHERE v_fathmm_pred = 'D' and f_ensembl_gp_id IS NOT NULL
GROUP BY f_chr, f_pos, f_alt, f_variant_name, gp_trans_id, f_total_samples
) t
WHERE var_frequency <= 0.01
GROUP BY gp_trans_id
LIMIT 10;
```
#####Presto
```sql
SELECT gp_trans_id
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM (
SELECT f_chr
     , f_pos
     , f_alt
     , f_variant_name
     , gp_trans_id
     , cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples) as var_frequency
FROM fact_agg_genotypes_counts_dims_orc
WHERE v_fathmm_pred = 'D' and f_ensembl_gp_id IS NOT NULL
GROUP BY f_chr, f_pos, f_alt, f_variant_name, gp_trans_id, f_total_samples
) t
WHERE var_frequency <= 0.01
GROUP BY gp_trans_id
LIMIT 10;
```
#####MonetDB
```sql
SELECT gp_trans_id
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM (
SELECT f_chr
     , f_pos
     , f_alt
     , f_variant_name
     , gp_trans_id
     , cast(SUM((CASE WHEN f_genotype='1/1' THEN 2 ELSE 1 END) * f_cnt_alter) as double) / (2 * f_total_samples) as var_frequency
FROM dwh.fact_agg_genotypes_counts_dims
WHERE v_fathmm_pred = 'D' and f_ensembl_gp_id IS NOT NULL
GROUP BY f_chr, f_pos, f_alt, f_variant_name, gp_trans_id, f_total_samples
) t
WHERE var_frequency <= 0.01
GROUP BY gp_trans_id
LIMIT 10;
```
######Kylin
```sql
select 
     gp_trans_id,
     SUM(var_frequency) as cum_freq,
     sum(distinct_variant_cnt)
FROM(
SELECT f_chr
        , f_pos
        , f_alt
        , f_variant_name
        , gp_trans_id
     , cast(SUM(f_cnt_alter*genotype_val) as double )/(2 * min(f_total_samples)) as var_frequency,
     COUNT(f_variant_name) as distinct_variant_cnt
FROM (
    SELECT f_chr
        , f_pos
        , f_alt
        , f_variant_name
        , gp_trans_id,
        max(f_total_samples) as f_total_samples,
        min(f_cnt_alter) as f_cnt_alter,
        case when f_genotype='1/1'THEN 2 else 1 end as genotype_val
    FROM fact_agg_genotypes_counts_dims_orc
    WHERE v_fathmm_pred = 'D'
    GROUP BY f_chr, f_pos, f_alt, f_variant_name, gp_trans_id,case when f_genotype='1/1'THEN 2 else 1 end
    )
group by f_chr, f_pos, f_alt, f_variant_name, gp_trans_id
)
WHERE var_frequency <= 0.01
group by gp_trans_id
limit 10;
```

###Query2b
####raw
#####Hive
```sql
SELECT gp_trans_id
     , gp_exon_num
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM( SELECT f_chr
       , f_pos
       , f_alt
       , f_variant_name
       , cast(SUM(if(f_genotype='1/1',2,1)) as double) / (2*s_cnt) as var_frequency
       , gp_trans_id
       , gp_exon_num
       , f_v_id
  FROM fact_new_orc
  LEFT JOIN (SELECT COUNT(DISTINCT f_sample_id) as s_cnt FROM fact_new_orc) sam_cnt  ON 1 = 1
  LEFT JOIN dim_genomic_position_ensembl ON f_ensembl_gp_id=gp_id
  WHERE f_ensembl_gp_id IS NOT NULL
  GROUP BY f_chr, f_pos, f_alt, f_variant_name, gp_trans_id, gp_exon_num, s_cnt, f_v_id
  ) var_freq 
LEFT JOIN dim_variant_predictions ON v_id=f_v_id
WHERE var_frequency <= 0.01 and v_fathmm_pred = 'D'
GROUP BY gp_trans_id, gp_exon_num
LIMIT 10;
```
#####SparkSQL
```sql
SELECT gp_trans_id
     , gp_exon_num
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM( SELECT f_chr
       , f_pos
       , f_alt
       , f_variant_name
       , cast(SUM(if(f_genotype='1/1',2,1)) as double) / (2*s_cnt) as var_frequency
       , gp_trans_id
       , gp_exon_num
       , f_v_id
  FROM fact_new_orc
  LEFT JOIN (SELECT COUNT(DISTINCT f_sample_id) as s_cnt FROM fact_new_orc) sam_cnt  ON 1 = 1
  LEFT JOIN dim_genomic_position_ensembl ON f_ensembl_gp_id=gp_id
  WHERE f_ensembl_gp_id IS NOT NULL
  GROUP BY f_chr, f_pos, f_alt, f_variant_name, gp_trans_id, gp_exon_num, s_cnt, f_v_id
  ) var_freq 
LEFT JOIN dim_variant_predictions ON v_id=f_v_id
WHERE var_frequency <= 0.01 and v_fathmm_pred = 'D'
GROUP BY gp_trans_id, gp_exon_num
LIMIT 10;
```
#####Presto
```sql
SELECT gp_trans_id
     , gp_exon_num
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM( SELECT f_chr
       , f_pos
       , f_alt
       , f_variant_name
       , cast(SUM(if(f_genotype='1/1',2,1)) as double) / (2*s_cnt) as var_frequency
       , gp_trans_id
       , gp_exon_num
       , f_v_id
  FROM fact_new_orc
  LEFT JOIN (SELECT COUNT(DISTINCT f_sample_id) as s_cnt FROM fact_new_orc) sam_cnt  ON 1 = 1
  LEFT JOIN dim_genomic_position_ensembl ON f_ensembl_gp_id=gp_id
  WHERE f_ensembl_gp_id IS NOT NULL
  GROUP BY f_chr, f_pos, f_alt, f_variant_name, gp_trans_id, gp_exon_num, s_cnt, f_v_id
  ) var_freq 
LEFT JOIN dim_variant_predictions ON v_id=f_v_id
WHERE var_frequency <= 0.01 and v_fathmm_pred = 'D'
GROUP BY gp_trans_id, gp_exon_num
LIMIT 10;
```

####aggr
#####Hive
```sql
SELECT gp_trans_id
     , gp_exon_num
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , (cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples)) as var_frequency
               , f_ensembl_gp_id
          FROM fact_agg_genotypes_counts_pq
          JOIN dim_genomic_position_ensembl ON f_ensembl_gp_id = gp_id
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_ensembl_gp_id, gp_exon_num, f_v_id, f_total_samples
          ) var_freq
ON f_ensembl_gp_id=gp_id
LEFT JOIN dim_variant_predictions ON f_v_id = v_id
WHERE var_frequency <= 0.01 and v_fathmm_pred = 'D'
GROUP BY gp_trans_id
LIMIT 10;
```
#####SparkSQL
```sql
SELECT gp_trans_id
     , gp_exon_num
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , (cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples)) as var_frequency
               , f_ensembl_gp_id
          FROM fact_agg_genotypes_counts_pq
          JOIN dim_genomic_position_ensembl ON f_ensembl_gp_id = gp_id
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_ensembl_gp_id, gp_exon_num, f_v_id, f_total_samples
          ) var_freq
ON f_ensembl_gp_id=gp_id
LEFT JOIN dim_variant_predictions ON f_v_id = v_id
WHERE var_frequency <= 0.01 and v_fathmm_pred = 'D'
GROUP BY gp_trans_id
LIMIT 10;
```
#####Presto
```sql
SELECT gp_trans_id
     , gp_exon_num
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , (cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples)) as var_frequency
               , f_ensembl_gp_id
          FROM fact_agg_genotypes_counts_pq
          JOIN dim_genomic_position_ensembl ON f_ensembl_gp_id = gp_id
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_ensembl_gp_id, gp_exon_num, f_v_id, f_total_samples
          ) var_freq
ON f_ensembl_gp_id=gp_id
LEFT JOIN dim_variant_predictions ON f_v_id = v_id
WHERE var_frequency <= 0.01 and v_fathmm_pred = 'D'
GROUP BY gp_trans_id
LIMIT 10;
```
#####MonetDB
```sql
SELECT gp_trans_id
     , gp_exon_num
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dwh.dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , (cast(SUM((CASE WHEN f_genotype='1/1' THEN 2 ELSE 1 END) * f_cnt_alter) as double) / (2 * f_total_samples)) as var_frequency
               , f_ensembl_gp_id
          FROM dwh.fact_agg_genotypes_counts
          JOIN dwh.dim_genomic_position_ensembl ON f_ensembl_gp_id = gp_id
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_ensembl_gp_id, gp_exon_num, f_v_id, f_total_samples
          ) var_freq
ON f_ensembl_gp_id=gp_id
LEFT JOIN dim_variant_predictions ON f_v_id = v_id
WHERE var_frequency <= 0.01 and v_fathmm_pred = 'D'
GROUP BY gp_trans_id,gp_exon_num
LIMIT 10;
```

####aggr+denorm
#####Hive
```sql
SELECT gp_trans_id
     , gp_exon_num
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM (
SELECT f_chr
     , f_pos
     , f_alt
     , f_variant_name
     , gp_trans_id
     , gp_exon_num
     , cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples) as var_frequency
FROM fact_agg_genotypes_counts_dims_orc
WHERE v_fathmm_pred = 'D' and f_ensembl_gp_id IS NOT NULL
GROUP BY f_chr, f_pos, f_alt, f_variant_name, gp_trans_id, gp_exon_num, f_total_samples
) t
WHERE var_frequency <= 0.01
GROUP BY gp_trans_id, gp_exon_num
LIMIT 10;
```
#####SparkSQL
```sql
SELECT gp_trans_id
     , gp_exon_num
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM (
SELECT f_chr
     , f_pos
     , f_alt
     , f_variant_name
     , gp_trans_id
     , gp_exon_num
     , cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples) as var_frequency
FROM fact_agg_genotypes_counts_dims_orc
WHERE v_fathmm_pred = 'D' and f_ensembl_gp_id IS NOT NULL
GROUP BY f_chr, f_pos, f_alt, f_variant_name, gp_trans_id, gp_exon_num, f_total_samples
) t
WHERE var_frequency <= 0.01
GROUP BY gp_trans_id, gp_exon_num
LIMIT 10;
```
#####Presto
```sql
SELECT gp_trans_id
     , gp_exon_num
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM (
SELECT f_chr
     , f_pos
     , f_alt
     , f_variant_name
     , gp_trans_id
     , gp_exon_num
     , cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples) as var_frequency
FROM fact_agg_genotypes_counts_dims_orc
WHERE v_fathmm_pred = 'D' and f_ensembl_gp_id IS NOT NULL
GROUP BY f_chr, f_pos, f_alt, f_variant_name, gp_trans_id, gp_exon_num, f_total_samples
) t
WHERE var_frequency <= 0.01
GROUP BY gp_trans_id, gp_exon_num
LIMIT 10;
```
#####MonetDB
```sql
SELECT gp_trans_id
     , gp_exon_num
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM (
SELECT f_chr
     , f_pos
     , f_alt
     , f_variant_name
     , gp_trans_id
     , gp_exon_num
     , cast(SUM((CASE WHEN f_genotype='1/1' THEN 2 ELSE 1 END) * f_cnt_alter) as double) / (2 * f_total_samples) as var_frequency
FROM dwh.fact_agg_genotypes_counts_dims
WHERE v_fathmm_pred = 'D' and f_ensembl_gp_id IS NOT NULL
GROUP BY f_chr, f_pos, f_alt, f_variant_name, gp_trans_id, gp_exon_num, f_total_samples
) t
WHERE var_frequency <= 0.01
GROUP BY gp_trans_id, gp_exon_num
LIMIT 10;
```
######Kylin
```sql
select 
     gp_trans_id
     , gp_exon_num,
     SUM(var_frequency) as cum_freq
FROM(
SELECT f_chr
        , f_pos
        , f_alt
        , f_variant_name
        , gp_trans_id
        , gp_exon_num
     , cast(SUM(f_cnt_alter*genotype_val) as double )/(2 * min(f_total_samples)) as var_frequency
FROM (
    SELECT f_chr
        , f_pos
        , f_alt
        , f_variant_name
        , gp_trans_id
        , gp_exon_num,
        COUNT(DISTINCT f_variant_name) as distinct_variant_cnt,
        max(f_total_samples) as f_total_samples,
        min(f_cnt_alter) as f_cnt_alter,
        case when f_genotype='1/1'THEN 2 else 1 end as genotype_val
    FROM fact_agg_genotypes_counts_dims_orc
    WHERE v_fathmm_pred = 'D'
    GROUP BY f_chr, f_pos, f_alt, f_variant_name, gp_trans_id, gp_exon_num,case when f_genotype='1/1'THEN 2 else 1 end
    )
group by f_chr, f_pos, f_alt, f_variant_name, gp_trans_id, gp_exon_num
)
WHERE var_frequency <= 0.01
group by gp_trans_id, gp_exon_num
limit 10;
```


##Query3

###Query3a
####raw
#####Hive
```sql
SELECT gp_trans_id
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , cast(SUM(if(f_genotype='1/1',2,1)) as double) / (2*s_cnt) as var_frequency
               , f_ensembl_gp_id, f_d_id
          FROM fact_new_pq
          LEFT JOIN (
                    SELECT  COUNT(DISTINCT f_sample_id) as s_cnt 
                    FROM fact_new_pq) sam_cnt  ON 1 = 1
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_v_id, s_cnt, f_ensembl_gp_id, f_d_id) var_freq 
ON f_ensembl_gp_id=gp_id
LEFT JOIN dim_variant_predictions ON v_id=f_v_id
LEFT JOIN dim_disease ON d_id=f_d_id
WHERE var_frequency <= 0.01 AND v_fathmm_pred = 'D' AND  d_omim_id='OMIM:308230'
GROUP BY gp_trans_id
LIMIT 10;
```
#####SparkSQL
```sql
SELECT gp_trans_id
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , cast(SUM(if(f_genotype='1/1',2,1)) as double) / (2*s_cnt) as var_frequency
               , f_ensembl_gp_id, f_d_id
          FROM fact_new_pq
          LEFT JOIN (
                    SELECT  COUNT(DISTINCT f_sample_id) as s_cnt 
                    FROM fact_new_pq) sam_cnt  ON 1 = 1
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_v_id, s_cnt, f_ensembl_gp_id, f_d_id) var_freq 
ON f_ensembl_gp_id=gp_id
LEFT JOIN dim_variant_predictions ON v_id=f_v_id
LEFT JOIN dim_disease ON d_id=f_d_id
WHERE var_frequency <= 0.01 AND v_fathmm_pred = 'D' AND  d_omim_id='OMIM:308230'
GROUP BY gp_trans_id
LIMIT 10;
```
#####Presto
```sql
SELECT gp_trans_id
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , cast(SUM(if(f_genotype='1/1',2,1)) as double) / (2*s_cnt) as var_frequency
               , f_ensembl_gp_id, f_d_id
          FROM fact_new_pq
          LEFT JOIN (
                    SELECT  COUNT(DISTINCT f_sample_id) as s_cnt 
                    FROM fact_new_pq) sam_cnt  ON 1 = 1
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_v_id, s_cnt, f_ensembl_gp_id, f_d_id) var_freq 
ON f_ensembl_gp_id=gp_id
LEFT JOIN dim_variant_predictions ON v_id=f_v_id
LEFT JOIN dim_disease ON d_id=f_d_id
WHERE var_frequency <= 0.01 AND v_fathmm_pred = 'D' AND  d_omim_id='OMIM:308230'
GROUP BY gp_trans_id
LIMIT 10;
```

####aggr
#####Hive
```sql
SELECT gp_trans_id
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , (cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples)) as var_frequency
               , f_ensembl_gp_id, f_d_id
          FROM fact_agg_genotypes_counts_pq
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_ensembl_gp_id, f_v_id, f_total_samples, f_d_id
          ) var_freq
ON f_ensembl_gp_id=gp_id
LEFT JOIN dim_variant_predictions ON f_v_id = v_id
LEFT JOIN dim_disease ON d_id=f_d_id
WHERE var_frequency <= 0.01 and v_fathmm_pred = 'D' AND d_omim_id='OMIM:308230'
GROUP BY gp_trans_id
LIMIT 10;
```
#####SparkSQL
```sql
SELECT gp_trans_id
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , (cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples)) as var_frequency
               , f_ensembl_gp_id, f_d_id
          FROM fact_agg_genotypes_counts_pq
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_ensembl_gp_id, f_v_id, f_total_samples, f_d_id
          ) var_freq
ON f_ensembl_gp_id=gp_id
LEFT JOIN dim_variant_predictions ON f_v_id = v_id
LEFT JOIN dim_disease ON d_id=f_d_id
WHERE var_frequency <= 0.01 and v_fathmm_pred = 'D' AND d_omim_id='OMIM:308230'
GROUP BY gp_trans_id
LIMIT 10;
```
#####Presto
```sql
SELECT gp_trans_id
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , (cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples)) as var_frequency
               , f_ensembl_gp_id, f_d_id
          FROM fact_agg_genotypes_counts_pq
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_ensembl_gp_id, f_v_id, f_total_samples, f_d_id
          ) var_freq
ON f_ensembl_gp_id=gp_id
LEFT JOIN dim_variant_predictions ON f_v_id = v_id
LEFT JOIN dim_disease ON d_id=f_d_id
WHERE var_frequency <= 0.01 and v_fathmm_pred = 'D' AND d_omim_id='OMIM:308230'
GROUP BY gp_trans_id
LIMIT 10;
```
#####MonetDB
```sql
SELECT gp_trans_id
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dwh.dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , (cast(SUM((CASE WHEN f_genotype='1/1' THEN 2 ELSE 1 END) * f_cnt_alter) as double) / (2 * f_total_samples)) as var_frequency
               , f_ensembl_gp_id, f_d_id
          FROM dwh.fact_agg_genotypes_counts
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_ensembl_gp_id, f_v_id, f_total_samples, f_d_id
          ) var_freq
ON f_ensembl_gp_id=gp_id
LEFT JOIN dwh.dim_variant_predictions ON f_v_id = v_id
LEFT JOIN dwh.dim_disease ON d_id=f_d_id
WHERE var_frequency <= 0.01 and v_fathmm_pred = 'D' AND d_omim_id='OMIM:308230'
GROUP BY gp_trans_id
LIMIT 10;
```

####aggr+denorm
#####Hive
```sql
SELECT gp_trans_id
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM (
SELECT f_chr
     , f_pos
     , f_alt
     , f_variant_name
     , gp_trans_id
     , cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples) as var_frequency
FROM fact_agg_genotypes_counts_dims_orc
WHERE v_fathmm_pred = 'D' and f_ensembl_gp_id IS NOT NULL AND d_omim_id='OMIM:308230'
GROUP BY f_chr, f_pos, f_alt, f_variant_name, gp_trans_id, f_total_samples
) t
WHERE var_frequency <= 0.01 
GROUP BY gp_trans_id
LIMIT 10;
```
#####SparkSQL
```sql
SELECT gp_trans_id
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM (
SELECT f_chr
     , f_pos
     , f_alt
     , f_variant_name
     , gp_trans_id
     , cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples) as var_frequency
FROM fact_agg_genotypes_counts_dims_orc
WHERE v_fathmm_pred = 'D' and f_ensembl_gp_id IS NOT NULL AND d_omim_id='OMIM:308230'
GROUP BY f_chr, f_pos, f_alt, f_variant_name, gp_trans_id, f_total_samples
) t
WHERE var_frequency <= 0.01 
GROUP BY gp_trans_id
LIMIT 10;
```
#####Presto
```sql
SELECT gp_trans_id
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM (
SELECT f_chr
     , f_pos
     , f_alt
     , f_variant_name
     , gp_trans_id
     , cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples) as var_frequency
FROM fact_agg_genotypes_counts_dims_orc
WHERE v_fathmm_pred = 'D' and f_ensembl_gp_id IS NOT NULL AND d_omim_id='OMIM:308230'
GROUP BY f_chr, f_pos, f_alt, f_variant_name, gp_trans_id, f_total_samples
) t
WHERE var_frequency <= 0.01 
GROUP BY gp_trans_id
LIMIT 10;
```
#####MonetDB
```sql
SELECT gp_trans_id
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM (
SELECT f_chr
     , f_pos
     , f_alt
     , f_variant_name
     , gp_trans_id
     , cast(SUM((CASE WHEN f_genotype='1/1' THEN 2 ELSE 1 END) * f_cnt_alter) as double) / (2 * f_total_samples) as var_frequency
FROM dwh.fact_agg_genotypes_counts_dims
WHERE v_fathmm_pred = 'D' and f_ensembl_gp_id IS NOT NULL AND d_omim_id='OMIM:308230'
GROUP BY f_chr, f_pos, f_alt, f_variant_name, gp_trans_id, f_total_samples
) t
WHERE var_frequency <= 0.01 
GROUP BY gp_trans_id
LIMIT 10;
```
######Kylin
```sql
select 
     gp_trans_id,
     SUM(var_frequency) as cum_freq
FROM(
SELECT f_chr
        , f_pos
        , f_alt
        , f_variant_name
        , gp_trans_id
     , cast(SUM(f_cnt_alter*genotype_val) as double )/(2 * min(f_total_samples)) as var_frequency
FROM (
    SELECT f_chr
        , f_pos
        , f_alt
        , f_variant_name
        , gp_trans_id,
        COUNT(DISTINCT f_variant_name) as distinct_variant_cnt,
        max(f_total_samples) as f_total_samples,
        min(f_cnt_alter) as f_cnt_alter,
        case when f_genotype='1/1'THEN 2 else 1 end as genotype_val
    FROM fact_agg_genotypes_counts_dims_orc
    WHERE v_fathmm_pred = 'D' and f_ensembl_gp_id IS NOT NULL AND d_omim_id='OMIM:308230'
    GROUP BY f_chr, f_pos, f_alt, f_variant_name, gp_trans_id, gp_exon_num,case when f_genotype='1/1'THEN 2 else 1 end
    )
group by f_chr, f_pos, f_alt, f_variant_name, gp_trans_id
)
WHERE var_frequency <= 0.01
group by gp_trans_id
limit 10;
```

###Query3b
####raw
#####Hive
```sql
SELECT gp_trans_id,
gp_exon_num
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , cast(SUM(if(f_genotype='1/1',2,1)) as double) / (2*s_cnt) as var_frequency
               , f_ensembl_gp_id, f_d_id
          FROM fact_new_pq
          LEFT JOIN (
                    SELECT  COUNT(DISTINCT f_sample_id) as s_cnt 
                    FROM fact_new_pq) sam_cnt  ON 1 = 1
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_v_id, s_cnt, f_ensembl_gp_id, f_d_id) var_freq 
ON f_ensembl_gp_id=gp_id
LEFT JOIN dim_variant_predictions ON v_id=f_v_id
LEFT JOIN dim_disease ON d_id=f_d_id
WHERE var_frequency <= 0.01 AND v_fathmm_pred = 'D' AND  d_omim_id='OMIM:308230'
GROUP BY gp_trans_id,gp_exon_num
LIMIT 10;
```
#####SparkSQL
```sql
SELECT gp_trans_id,
gp_exon_num
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , cast(SUM(if(f_genotype='1/1',2,1)) as double) / (2*s_cnt) as var_frequency
               , f_ensembl_gp_id, f_d_id
          FROM fact_new_pq
          LEFT JOIN (
                    SELECT  COUNT(DISTINCT f_sample_id) as s_cnt 
                    FROM fact_new_pq) sam_cnt  ON 1 = 1
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_v_id, s_cnt, f_ensembl_gp_id, f_d_id) var_freq 
ON f_ensembl_gp_id=gp_id
LEFT JOIN dim_variant_predictions ON v_id=f_v_id
LEFT JOIN dim_disease ON d_id=f_d_id
WHERE var_frequency <= 0.01 AND v_fathmm_pred = 'D' AND  d_omim_id='OMIM:308230'
GROUP BY gp_trans_id,gp_exon_num
LIMIT 10;
```
#####Presto
```sql
SELECT gp_trans_id,
gp_exon_num
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , cast(SUM(if(f_genotype='1/1',2,1)) as double) / (2*s_cnt) as var_frequency
               , f_ensembl_gp_id, f_d_id
          FROM fact_new_pq
          LEFT JOIN (
                    SELECT  COUNT(DISTINCT f_sample_id) as s_cnt 
                    FROM fact_new_pq) sam_cnt  ON 1 = 1
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_v_id, s_cnt, f_ensembl_gp_id, f_d_id) var_freq 
ON f_ensembl_gp_id=gp_id
LEFT JOIN dim_variant_predictions ON v_id=f_v_id
LEFT JOIN dim_disease ON d_id=f_d_id
WHERE var_frequency <= 0.01 AND v_fathmm_pred = 'D' AND  d_omim_id='OMIM:308230'
GROUP BY gp_trans_id,gp_exon_num
LIMIT 10;
```
####aggr
#####Hive
```sql
SELECT gp_trans_id,
gp_exon_num
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , (cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples)) as var_frequency
               , f_ensembl_gp_id, f_d_id
          FROM fact_agg_genotypes_counts_pq
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_ensembl_gp_id, f_v_id, f_total_samples, f_d_id
          ) var_freq
ON f_ensembl_gp_id=gp_id
LEFT JOIN dim_variant_predictions ON f_v_id = v_id
LEFT JOIN dim_disease ON d_id=f_d_id
WHERE var_frequency <= 0.01 and v_fathmm_pred = 'D' AND d_omim_id='OMIM:308230'
GROUP BY gp_trans_id,gp_exon_num
LIMIT 10;
```
#####SparkSQL
```sql
SELECT gp_trans_id,
gp_exon_num
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , (cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples)) as var_frequency
               , f_ensembl_gp_id, f_d_id
          FROM fact_agg_genotypes_counts_pq
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_ensembl_gp_id, f_v_id, f_total_samples, f_d_id
          ) var_freq
ON f_ensembl_gp_id=gp_id
LEFT JOIN dim_variant_predictions ON f_v_id = v_id
LEFT JOIN dim_disease ON d_id=f_d_id
WHERE var_frequency <= 0.01 and v_fathmm_pred = 'D' AND d_omim_id='OMIM:308230'
GROUP BY gp_trans_id,gp_exon_num
LIMIT 10;
```
#####Presto
```sql
SELECT gp_trans_id,
gp_exon_num
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , (cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples)) as var_frequency
               , f_ensembl_gp_id, f_d_id
          FROM fact_agg_genotypes_counts_pq
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_ensembl_gp_id, f_v_id, f_total_samples, f_d_id
          ) var_freq
ON f_ensembl_gp_id=gp_id
LEFT JOIN dim_variant_predictions ON f_v_id = v_id
LEFT JOIN dim_disease ON d_id=f_d_id
WHERE var_frequency <= 0.01 and v_fathmm_pred = 'D' AND d_omim_id='OMIM:308230'
GROUP BY gp_trans_id,gp_exon_num
LIMIT 10;
```
#####MonetDB
```sql
SELECT gp_trans_id,
gp_exon_num
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM dwh.dim_genomic_position_ensembl
LEFT JOIN (
          SELECT f_chr
               , f_pos
               , f_alt
               , f_v_id
               , f_variant_name
               , (cast(SUM((CASE WHEN f_genotype='1/1' THEN 2 ELSE 1 END) * f_cnt_alter) as double) / (2 * f_total_samples)) as var_frequency
               , f_ensembl_gp_id, f_d_id
          FROM dwh.fact_agg_genotypes_counts
          WHERE f_ensembl_gp_id IS NOT NULL
          GROUP BY f_chr, f_pos, f_alt, f_variant_name, f_ensembl_gp_id, f_v_id, f_total_samples, f_d_id
          ) var_freq
ON f_ensembl_gp_id=gp_id
LEFT JOIN dwh.dim_variant_predictions ON f_v_id = v_id
LEFT JOIN dwh.dim_disease ON d_id=f_d_id
WHERE var_frequency <= 0.01 and v_fathmm_pred = 'D' AND d_omim_id='OMIM:308230'
GROUP BY gp_trans_id,gp_exon_num
LIMIT 10;
```
####aggr+denorm
#####Hive
```sql
SELECT gp_trans_id,
gp_exon_num
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM (
SELECT f_chr
     , f_pos
     , f_alt
     , f_variant_name
     , gp_trans_id,
    gp_exon_num
     , cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples) as var_frequency
FROM fact_agg_genotypes_counts_dims_orc
WHERE v_fathmm_pred = 'D' and f_ensembl_gp_id IS NOT NULL
GROUP BY f_chr, f_pos, f_alt, f_variant_name, gp_trans_id,gp_exon_num, f_total_samples
) t
WHERE var_frequency <= 0.01 AND d_omim_id='OMIM:308230'
GROUP BY gp_trans_id,gp_exon_num
LIMIT 10;
```
#####SparkSQL
```sql
SELECT gp_trans_id,
gp_exon_num
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM (
SELECT f_chr
     , f_pos
     , f_alt
     , f_variant_name
     , gp_trans_id,
    gp_exon_num
     , cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples) as var_frequency
FROM fact_agg_genotypes_counts_dims_orc
WHERE v_fathmm_pred = 'D' and f_ensembl_gp_id IS NOT NULL
GROUP BY f_chr, f_pos, f_alt, f_variant_name, gp_trans_id,gp_exon_num, f_total_samples
) t
WHERE var_frequency <= 0.01 AND d_omim_id='OMIM:308230'
GROUP BY gp_trans_id,gp_exon_num
LIMIT 10;
```
#####Presto
```sql
SELECT gp_trans_id,
gp_exon_num
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM (
SELECT f_chr
     , f_pos
     , f_alt
     , f_variant_name
     , gp_trans_id,
    gp_exon_num
     , cast(SUM(if(f_genotype='1/1',2,1) * f_cnt_alter) as double) / (2 * f_total_samples) as var_frequency
FROM fact_agg_genotypes_counts_dims_orc
WHERE v_fathmm_pred = 'D' and f_ensembl_gp_id IS NOT NULL
GROUP BY f_chr, f_pos, f_alt, f_variant_name, gp_trans_id,gp_exon_num, f_total_samples
) t
WHERE var_frequency <= 0.01 AND d_omim_id='OMIM:308230'
GROUP BY gp_trans_id,gp_exon_num
LIMIT 10;
```
#####MonetDB
```sql
SELECT gp_trans_id,
       gp_exon_num
     , COUNT(DISTINCT f_variant_name) as distinct_variant_cnt
     , SUM(var_frequency) as cum_freq
FROM (
SELECT f_chr
     , f_pos
     , f_alt
     , f_variant_name
     , gp_trans_id,
       gp_exon_num
     , cast(SUM((CASE WHEN f_genotype='1/1' THEN 2 ELSE 1 END) * f_cnt_alter) as double) / (2 * f_total_samples) as var_frequency
FROM dwh.fact_agg_genotypes_counts_dims
WHERE v_fathmm_pred = 'D' and f_ensembl_gp_id IS NOT NULL AND d_omim_id='OMIM:308230'
GROUP BY f_chr, f_pos, f_alt, f_variant_name, gp_trans_id,gp_exon_num, f_total_samples
) t
WHERE var_frequency <= 0.01 
GROUP BY gp_trans_id,gp_exon_num
LIMIT 10;
```
######Kylin
```sql
select 
     gp_trans_id
     , gp_exon_num,
     SUM(var_frequency) as cum_freq
FROM(
SELECT f_chr
        , f_pos
        , f_alt
        , f_variant_name
        , gp_trans_id
        , gp_exon_num
     , cast(SUM(f_cnt_alter*genotype_val) as double )/(2 * min(f_total_samples)) as var_frequency
FROM (
    SELECT f_chr
        , f_pos
        , f_alt
        , f_variant_name
        , gp_trans_id
        , gp_exon_num,
        COUNT(DISTINCT f_variant_name) as distinct_variant_cnt,
        max(f_total_samples) as f_total_samples,
        min(f_cnt_alter) as f_cnt_alter,
        case when f_genotype='1/1'THEN 2 else 1 end as genotype_val
    FROM fact_agg_genotypes_counts_dims_orc
    WHERE v_fathmm_pred = 'D' and f_ensembl_gp_id IS NOT NULL AND d_omim_id='OMIM:308230'
    GROUP BY f_chr, f_pos, f_alt, f_variant_name, gp_trans_id, gp_exon_num,case when f_genotype='1/1'THEN 2 else 1 end
    )
group by f_chr, f_pos, f_alt, f_variant_name, gp_trans_id,gp_exon_num
)
WHERE var_frequency <= 0.01
group by gp_trans_id, gp_exon_num
limit 10;
```
##Query4

###Query4a
####raw
#####Hive
```sql
SELECT
      gp_trans_id
    , min(avg_total_depth) as min
    , percentile_approx(avg_total_depth, 0.25) as 25_percentile
    , percentile_approx(avg_total_depth, 0.5) as median
    , percentile_approx(avg_total_depth, 0.75) as 75_percentile
    , max(avg_total_depth) as max
FROM
  (SELECT
    avg(f_total_depth) as avg_total_depth
  , f_chr
  , f_pos
  , f_ensembl_gp_id
  FROM fact_new_pq
  GROUP BY f_chr, f_pos, f_ensembl_gp_id) facts
RIGHT JOIN dim_genomic_position_ensembl ON f_ensembl_gp_id = gp_id
GROUP BY gp_trans_id
ORDER BY gp_trans_id
limit 10;
```
#####SparkSQL
```sql
SELECT
      gp_trans_id
    , min(avg_total_depth) as min
    , percentile_approx(avg_total_depth, 0.25) as 25_percentile
    , percentile_approx(avg_total_depth, 0.5) as median
    , percentile_approx(avg_total_depth, 0.75) as 75_percentile
    , max(avg_total_depth) as max
FROM
  (SELECT
    avg(f_total_depth) as avg_total_depth
  , f_chr
  , f_pos
  , f_ensembl_gp_id
  FROM fact_new_pq
  GROUP BY f_chr, f_pos, f_ensembl_gp_id) facts
RIGHT JOIN dim_genomic_position_ensembl ON f_ensembl_gp_id = gp_id
GROUP BY gp_trans_id
ORDER BY gp_trans_id
limit 10;
```
#####Presto
```sql
SELECT
      gp_trans_id
    , min(avg_total_depth) as min
    , Approx_percentile(avg_total_depth, 0.25) as "25_percentile"
    , Approx_percentile(avg_total_depth, 0.5) as median
    , Approx_percentile(avg_total_depth, 0.75) as "75_percentile"
    , max(avg_total_depth) as max
FROM
  (SELECT
    avg(f_total_depth) as avg_total_depth
  , f_chr
  , f_pos
  , f_ensembl_gp_id
  FROM fact_new_pq
  GROUP BY f_chr, f_pos, f_ensembl_gp_id) facts
RIGHT JOIN dim_genomic_position_ensembl ON f_ensembl_gp_id = gp_id
GROUP BY gp_trans_id
ORDER BY gp_trans_id
limit 10;
```
####aggr
#####Hive
```sql
SELECT gp_trans_id, 
       Min(avg_total_depth)                     AS min, 
       Percentile_approx(avg_total_depth, 0.25) AS 25_percentile, 
       Percentile_approx(avg_total_depth, 0.5)  AS median, 
       Percentile_approx(avg_total_depth, 0.75) AS 75_percentile, 
       Max(avg_total_depth)                     AS max 
FROM   (SELECT SUM(f_sum_total_depth) / SUM(f_cnt_alter) AS avg_total_depth, 
               f_chr, 
               f_pos, 
               f_ensembl_gp_id 
        FROM   dwh.fact_agg_counts 
        GROUP  BY f_chr, 
                  f_pos, 
                  f_ensembl_gp_id) facts 
       RIGHT JOIN dim_genomic_position_ensembl 
               ON f_ensembl_gp_id = gp_id 
GROUP  BY gp_trans_id
ORDER  BY gp_trans_id 
limit 10
```
#####SparkSQL
```sql
SELECT gp_trans_id, 
       Min(avg_total_depth)                     AS min, 
       Percentile_approx(avg_total_depth, 0.25) AS 25_percentile, 
       Percentile_approx(avg_total_depth, 0.5)  AS median, 
       Percentile_approx(avg_total_depth, 0.75) AS 75_percentile, 
       Max(avg_total_depth)                     AS max 
FROM   (SELECT SUM(f_sum_total_depth) / SUM(f_cnt_alter) AS avg_total_depth, 
               f_chr, 
               f_pos, 
               f_ensembl_gp_id 
        FROM   dwh.fact_agg_counts 
        GROUP  BY f_chr, 
                  f_pos, 
                  f_ensembl_gp_id) facts 
       RIGHT JOIN dim_genomic_position_ensembl 
               ON f_ensembl_gp_id = gp_id 
GROUP  BY gp_trans_id
ORDER  BY gp_trans_id 
limit 10;
```
#####Presto
```sql
SELECT gp_trans_id, 
       Min(avg_total_depth)                     AS min, 
       Approx_percentile(avg_total_depth, 0.25) AS 25_percentile, 
       Approx_percentile(avg_total_depth, 0.5)  AS median, 
       Approx_percentile(avg_total_depth, 0.75) AS 75_percentile, 
       Max(avg_total_depth)                     AS max 
FROM   (SELECT SUM(f_sum_total_depth) / SUM(f_cnt_alter) AS avg_total_depth, 
               f_chr, 
               f_pos, 
               f_ensembl_gp_id 
        FROM   dwh.fact_agg_counts 
        GROUP  BY f_chr, 
                  f_pos, 
                  f_ensembl_gp_id) facts 
       RIGHT JOIN dim_genomic_position_ensembl 
               ON f_ensembl_gp_id = gp_id 
GROUP  BY gp_trans_id
ORDER  BY gp_trans_id; 
```
#####MonetDB
``sql
SELECT gp_trans_id, 
   Min(avg_total_depth)                     AS min_t, 
       QUANTILE(avg_total_depth, 0.25) AS "25_percentile", 
       QUANTILE(avg_total_depth, 0.5)  AS median, 
       QUANTILE(avg_total_depth, 0.75) AS "75_percentile", 
       Max(avg_total_depth)                     AS max_t 
FROM   (SELECT SUM(f_sum_total_depth) / SUM(f_cnt_alter) AS avg_total_depth, 
               f_chr, 
               f_pos, 
               f_ensembl_gp_id,
               gp_trans_id  
        FROM   dwh.fact_agg_genotypes_counts
        RIGHT JOIN dwh.dim_genomic_position_ensembl 
               ON f_ensembl_gp_id = gp_id
        GROUP  BY f_chr, 
                  f_pos, 
                  f_ensembl_gp_id,
                  gp_trans_id 
       ) sq 
GROUP  BY gp_trans_id
ORDER  BY gp_trans_id
limit 10; 
```

####aggr+denorm
#####Hive
```sql
SELECT gp_trans_id, 
       Min(avg_total_depth)                     AS min, 
       Percentile_approx(avg_total_depth, 0.25) AS 25_percentile, 
       Percentile_approx(avg_total_depth, 0.5)  AS median, 
       Percentile_approx(avg_total_depth, 0.75) AS 75_percentile, 
       Max(avg_total_depth)                     AS max 
FROM   (SELECT SUM(f_sum_total_depth) / SUM(f_cnt_alter) AS avg_total_depth, 
               f_chr, 
               f_pos, 
               f_ensembl_gp_id 
        FROM   dwh.fact_agg_counts_dims
        GROUP  BY f_chr, 
                  f_pos, 
                  f_ensembl_gp_id) facts 
       RIGHT JOIN dim_genomic_position_ensembl 
               ON f_ensembl_gp_id = gp_id  
GROUP  BY gp_trans_id
ORDER  BY gp_trans_id
limit 10; 
```
#####SparkSQL
```sql
SELECT gp_trans_id, 
       Min(avg_total_depth)                     AS min, 
       Percentile_approx(avg_total_depth, 0.25) AS 25_percentile, 
       Percentile_approx(avg_total_depth, 0.5)  AS median, 
       Percentile_approx(avg_total_depth, 0.75) AS 75_percentile, 
       Max(avg_total_depth)                     AS max 
FROM   (SELECT SUM(f_sum_total_depth) / SUM(f_cnt_alter) AS avg_total_depth, 
               f_chr, 
               f_pos, 
               f_ensembl_gp_id 
        FROM   dwh.fact_agg_counts_dims
        GROUP  BY f_chr, 
                  f_pos, 
                  f_ensembl_gp_id) facts 
       RIGHT JOIN dim_genomic_position_ensembl 
               ON f_ensembl_gp_id = gp_id  
GROUP  BY gp_trans_id
ORDER  BY gp_trans_id
limit 10; 
#####Presto
```sql
SELECT gp_trans_id, 
       Min(avg_total_depth)                     AS min, 
       Approx_percentile(avg_total_depth, 0.25) AS 25_percentile, 
       Approx_percentile(avg_total_depth, 0.5)  AS median, 
       Approx_percentile(avg_total_depth, 0.75) AS 75_percentile, 
       Max(avg_total_depth)                     AS max 
FROM   (SELECT SUM(f_sum_total_depth) / SUM(f_cnt_alter) AS avg_total_depth, 
               f_chr, 
               f_pos, 
               f_ensembl_gp_id 
        FROM   dwh.fact_agg_counts_dims
        GROUP  BY f_chr, 
                  f_pos, 
                  f_ensembl_gp_id) facts 
       RIGHT JOIN dim_genomic_position_ensembl 
               ON f_ensembl_gp_id = gp_id  
GROUP  BY gp_trans_id
ORDER  BY gp_trans_id
limit 10;
``` 
#####MonetDB
```sql
SELECT gp_trans_id, 
   Min(avg_total_depth)                     AS min_t, 
       QUANTILE(avg_total_depth, 0.25) AS "25_percentile", 
       QUANTILE(avg_total_depth, 0.5)  AS median, 
       QUANTILE(avg_total_depth, 0.75) AS "75_percentile", 
       Max(avg_total_depth)                     AS max_t 
FROM   (SELECT SUM(f_sum_total_depth) / SUM(f_cnt_alter) AS avg_total_depth, 
               f_chr, 
               f_pos, 
               f_ensembl_gp_id,
               gp_trans_id 
        FROM   dwh.fact_agg_genotypes_counts_dims
        GROUP  BY f_chr, 
                  f_pos, 
                  f_ensembl_gp_id,
                    gp_trans_id) facts 
GROUP  BY gp_trans_id
ORDER  BY gp_trans_id
limit 10; 
```
######Kylin
```sql
SELECT gp_trans_id, 
   Min(avg_total_depth)                     AS min_t, 
       Max(avg_total_depth)                     AS max_t 
FROM   (SELECT SUM(f_sum_total_depth) / SUM(f_cnt_alter) AS avg_total_depth, 
               f_chr, 
               f_pos, 
               f_ensembl_gp_id,
               gp_trans_id 
        FROM   dwh.fact_agg_genotypes_counts_dims_orc
        GROUP  BY f_chr, 
                  f_pos, 
                  f_ensembl_gp_id,
                    gp_trans_id) facts 
GROUP  BY gp_trans_id
ORDER  BY gp_trans_id
limit 10; 
```
###Query4b
####raw
#####Hive
```sql
SELECT
      gp_trans_id
    , gp_exon_num
    , min(avg_total_depth) as min
    , percentile_approx(avg_total_depth, 0.25) as 25_percentile
    , percentile_approx(avg_total_depth, 0.5) as median
    , percentile_approx(avg_total_depth, 0.75) as 75_percentile
    , max(avg_total_depth) as max
FROM
  (SELECT
    avg(f_total_depth) as avg_total_depth
  , f_chr
  , f_pos
  , f_ensembl_gp_id
  FROM fact_new_pq
  GROUP BY f_chr, f_pos, f_ensembl_gp_id) facts
RIGHT JOIN dim_genomic_position_ensembl ON f_ensembl_gp_id = gp_id
WHERE gp_trans_id = 'ENST00000424598'
GROUP BY gp_trans_id, gp_exon_num
ORDER BY gp_exon_num;
```
#####SparkSQL
```sql
SELECT
      gp_trans_id
    , gp_exon_num
    , min(avg_total_depth) as min
    , percentile_approx(avg_total_depth, 0.25) as 25_percentile
    , percentile_approx(avg_total_depth, 0.5) as median
    , percentile_approx(avg_total_depth, 0.75) as 75_percentile
    , max(avg_total_depth) as max
FROM
  (SELECT
    avg(f_total_depth) as avg_total_depth
  , f_chr
  , f_pos
  , f_ensembl_gp_id
  FROM fact_new_pq
  GROUP BY f_chr, f_pos, f_ensembl_gp_id) facts
RIGHT JOIN dim_genomic_position_ensembl ON f_ensembl_gp_id = gp_id
WHERE gp_trans_id = 'ENST00000424598'
GROUP BY gp_trans_id, gp_exon_num
ORDER BY gp_exon_num;
```
#####Presto
```sql
SELECT
      gp_trans_id
    , gp_exon_num
    , min(avg_total_depth) as min
    , Approx_percentile(avg_total_depth, 0.25) as "25_percentile"
    , Approx_percentile(avg_total_depth, 0.5) as median
    , Approx_percentile(avg_total_depth, 0.75) as "75_percentile"
    , max(avg_total_depth) as max
FROM
  (SELECT
    avg(f_total_depth) as avg_total_depth
  , f_chr
  , f_pos
  , f_ensembl_gp_id
  FROM fact_new_pq
  GROUP BY f_chr, f_pos, f_ensembl_gp_id) facts
RIGHT JOIN dim_genomic_position_ensembl ON f_ensembl_gp_id = gp_id
WHERE gp_trans_id = 'ENST00000424598'
GROUP BY gp_trans_id, gp_exon_num
ORDER BY gp_exon_num;
```
####aggr
#####Hive
```sql
SELECT gp_trans_id, 
       gp_exon_num, 
       Min(avg_total_depth)                     AS min, 
       Percentile_approx(avg_total_depth, 0.25) AS 25_percentile, 
       Percentile_approx(avg_total_depth, 0.5)  AS median, 
       Percentile_approx(avg_total_depth, 0.75) AS 75_percentile, 
       Max(avg_total_depth)                     AS max 
FROM   (SELECT SUM(f_sum_total_depth) / SUM(f_cnt_alter) AS avg_total_depth, 
               f_chr, 
               f_pos, 
               f_ensembl_gp_id 
        FROM   dwh.fact_agg_genotypes_counts_orc_partitioned
        GROUP  BY f_chr, 
                  f_pos, 
                  f_ensembl_gp_id) facts 
       RIGHT JOIN dim_genomic_position_ensembl 
               ON f_ensembl_gp_id = gp_id 
WHERE  gp_trans_id = 'ENST00000424598' 
GROUP  BY gp_trans_id, 
          gp_exon_num 
ORDER  BY gp_exon_num; 
```
#####SparkSQL
```sql
SELECT gp_trans_id, 
       gp_exon_num, 
       Min(avg_total_depth)                     AS min, 
       Percentile_approx(avg_total_depth, 0.25) AS 25_percentile, 
       Percentile_approx(avg_total_depth, 0.5)  AS median, 
       Percentile_approx(avg_total_depth, 0.75) AS 75_percentile, 
       Max(avg_total_depth)                     AS max 
FROM   (SELECT SUM(f_sum_total_depth) / SUM(f_cnt_alter) AS avg_total_depth, 
               f_chr, 
               f_pos, 
               f_ensembl_gp_id 
        FROM   dwh.fact_agg_genotypes_counts_orc_partitioned
        GROUP  BY f_chr, 
                  f_pos, 
                  f_ensembl_gp_id) facts 
       RIGHT JOIN dim_genomic_position_ensembl 
               ON f_ensembl_gp_id = gp_id 
WHERE  gp_trans_id = 'ENST00000424598' 
GROUP  BY gp_trans_id, 
          gp_exon_num 
ORDER  BY gp_exon_num; 
```

#####Presto
```sql
SELECT gp_trans_id, 
       gp_exon_num, 
       Min(avg_total_depth)                     AS min, 
       Approx_percentile(avg_total_depth, 0.25) AS "25_percentile", 
       Approx_percentile(avg_total_depth, 0.5)  AS median, 
       Approx_percentile(avg_total_depth, 0.75) AS "75_percentile", 
       Max(avg_total_depth)                     AS max 
FROM   (SELECT SUM(f_sum_total_depth) / SUM(f_cnt_alter) AS avg_total_depth, 
               f_chr, 
               f_pos, 
               f_ensembl_gp_id 
        FROM   dwh.fact_agg_genotypes_counts_pq
        GROUP  BY f_chr, 
                  f_pos, 
                  f_ensembl_gp_id) facts 
       RIGHT JOIN dim_genomic_position_ensembl 
               ON f_ensembl_gp_id = gp_id 
WHERE  gp_trans_id = 'ENST00000424598' 
GROUP  BY gp_trans_id, 
          gp_exon_num 
ORDER  BY gp_exon_num; 
```
#####MonetDB
```sql
SELECT gp_trans_id, 
       gp_exon_num, 
       Min(avg_total_depth)                     AS min_t, 
       QUANTILE(avg_total_depth, 0.25) AS "25_percentile", 
       QUANTILE(avg_total_depth, 0.5)  AS median, 
       QUANTILE(avg_total_depth, 0.75) AS "75_percentile", 
       Max(avg_total_depth)                     AS max_t 
FROM   (SELECT SUM(f_sum_total_depth) / SUM(f_cnt_alter) AS avg_total_depth, 
               f_chr, 
               f_pos, 
               f_ensembl_gp_id 
        FROM   dwh.fact_agg_genotypes_counts
        GROUP  BY f_chr, 
                  f_pos, 
                  f_ensembl_gp_id) facts 
       RIGHT JOIN dwh.dim_genomic_position_ensembl 
               ON f_ensembl_gp_id = gp_id 
WHERE  gp_trans_id = 'ENST00000424598' 
GROUP  BY gp_trans_id, 
          gp_exon_num 
ORDER  BY gp_exon_num;
```

####aggr+denorm
#####Hive
```sql
SELECT gp_trans_id, 
       gp_exon_num, 
       Min(avg_total_depth)                     AS min, 
       Percentile_approx(avg_total_depth, 0.25) AS 25_percentile, 
       Percentile_approx(avg_total_depth, 0.5)  AS median, 
       Percentile_approx(avg_total_depth, 0.75) AS 75_percentile, 
       Max(avg_total_depth)                     AS max 
FROM   (SELECT SUM(f_sum_total_depth) / SUM(f_cnt_alter) AS avg_total_depth, 
               f_chr, 
               f_pos, 
               f_ensembl_gp_id,
               gp_trans_id,
               gp_exon_num
        FROM   dwh.fact_agg_genotypes_counts_dims_pq
        GROUP  BY f_chr, 
                  f_pos, 
                  f_ensembl_gp_id,
                  gp_trans_id,
                  gp_exon_num) facts 
WHERE  gp_trans_id = 'ENST00000424598' 
GROUP  BY gp_trans_id, 
          gp_exon_num 
ORDER  BY gp_exon_num; 
```
#####SparkSQL
```sql
SELECT gp_trans_id, 
       gp_exon_num, 
       Min(avg_total_depth)                     AS min, 
       Percentile_approx(avg_total_depth, 0.25) AS 25_percentile, 
       Percentile_approx(avg_total_depth, 0.5)  AS median, 
       Percentile_approx(avg_total_depth, 0.75) AS 75_percentile, 
       Max(avg_total_depth)                     AS max 
FROM   (SELECT SUM(f_sum_total_depth) / SUM(f_cnt_alter) AS avg_total_depth, 
               f_chr, 
               f_pos, 
               f_ensembl_gp_id,
               gp_trans_id,
               gp_exon_num
        FROM   dwh.fact_agg_genotypes_counts_dims_pq
        GROUP  BY f_chr, 
                  f_pos, 
                  f_ensembl_gp_id,
                  gp_trans_id,
                  gp_exon_num) facts 
WHERE  gp_trans_id = 'ENST00000424598' 
GROUP  BY gp_trans_id, 
          gp_exon_num 
ORDER  BY gp_exon_num;
```
#####Presto
```sql
SELECT gp_trans_id, 
       gp_exon_num, 
       Min(avg_total_depth)                     AS min, 
       Approx_percentile(avg_total_depth, 0.25) AS "25_percentile", 
       Approx_percentile(avg_total_depth, 0.5)  AS median, 
       Approx_percentile(avg_total_depth, 0.75) AS "75_percentile", 
       Max(avg_total_depth)                     AS max 
FROM   (SELECT SUM(f_sum_total_depth) / SUM(f_cnt_alter) AS avg_total_depth, 
               f_chr, 
               f_pos, 
               f_ensembl_gp_id,
               gp_trans_id,
               gp_exon_num               
        FROM   dwh.fact_agg_genotypes_counts_dims_orc
        GROUP  BY f_chr, 
                  f_pos, 
                  f_ensembl_gp_id,
                  gp_trans_id,
                  gp_exon_num) facts 
WHERE  gp_trans_id = 'ENST00000424598' 
GROUP  BY gp_trans_id, 
          gp_exon_num 
ORDER  BY gp_exon_num; 
```
#####MonetDB
```sql
SELECT gp_trans_id, 
       gp_exon_num, 
       Min(avg_total_depth)                     AS min_t, 
        QUANTILE(avg_total_depth, 0.25) AS "25_percentile",  
QUANTILE(avg_total_depth, 0.50) AS "median",
QUANTILE(avg_total_depth, 0.75) AS "25_percentile",
       Max(avg_total_depth)                     AS max_t 
FROM   (SELECT Sum(f_sum_total_depth) / Sum(f_cnt_alter) AS avg_total_depth, 
               f_chr, 
               f_pos, 
               f_ensembl_gp_id, 
               gp_exon_num, 
               gp_trans_id 
        FROM   dwh.fact_agg_genotypes_counts_dims 
        WHERE  f_chr='chr7' and gp_trans_id = 'ENST00000424598' 
        GROUP  BY f_chr, 
                  f_pos, 
                  f_ensembl_gp_id, 
                  gp_trans_id, 
                  gp_exon_num) sq 
GROUP  BY gp_trans_id, 
          gp_exon_num 
ORDER  BY gp_exon_num; 
```
######Kylin
```sql
SELECT gp_trans_id, 
       gp_exon_num, 
       Min(avg_total_depth)                     AS min_t, 
       Max(avg_total_depth)                     AS max_t 
FROM   (SELECT Sum(f_sum_total_depth) / Sum(f_cnt_alter) AS avg_total_depth, 
               f_chr, 
               f_pos, 
               f_ensembl_gp_id, 
               gp_exon_num, 
               gp_trans_id 
        FROM   dwh.fact_agg_genotypes_counts_dims_orc 
  WHERE  f_chr='chr7' and gp_trans_id = 'ENST00000424598' 
        GROUP  BY f_chr, 
                  f_pos, 
                  f_ensembl_gp_id, 
                  gp_trans_id, 
                  gp_exon_num) sq 
GROUP  BY gp_trans_id, 
          gp_exon_num 
ORDER  BY gp_exon_num; 
```

###Query5
####raw
###### Hive/SparkSQL/Presto/Impala

```sql
SELECT DISTINCT f_chr
                    , f_pos
                    , f_alt
                    , f_sample_id
                    , if(f_genotype='1/1',2,1) as genotype_val 
      FROM fact_new_orc 
      WHERE f_chr = 'chr1' AND f_pos > 1000000 AND f_pos < 2000000 AND f_sample_id =13685 LIMIT 100;
```
