# SQL Optimization Techniques (DB Project)

A database systems project benchmarking four query optimization techniques — **indexing, caching, partitioning, and sharding** — on a large healthcare dataset using MySQL and Python.

> Companion paper: *Optimizing SQL Databases for Big Data Workloads: Techniques and Best Practices*

## Techniques implemented

| Technique | Script(s) |
|---|---|
| Indexing | [`indexing.py`](./indexing.py) |
| Caching | [`Caching.py`](./Caching.py) |
| Range Partitioning | [`rangePartitioning.py`](./rangePartitioning.py) |
| Hash Partitioning | [`hashPartitioning.py`](./hashPartitioning.py) |
| Sharding | [`sharding.py`](./sharding.py) |

Each technique has its own connector script (`sqlConnector*.py`) that sets up the database/tables before the corresponding benchmark script runs the queries in [`queries.py`](./queries.py) and measures execution time.

## Dataset
[Healthcare dataset on Kaggle](https://www.kaggle.com/datasets/jpmiller/healthcare) — `hospitals.csv` and `hospital_prices.csv`.

## Setup

### Requirements
- MySQL
- MySQL Workbench
- Python 3
- `mysql-connector`, `pandas`
- An IDE (e.g. VS Code)

### MySQL Workbench configuration
1. Install Workbench and move it to your Applications folder
2. Set up your root user and password
3. Create the database:
   ```sql
   CREATE DATABASE "YOUR_DB_NAME";
   ```
4. Enable large dataset support:
   ```sql
   SET GLOBAL local_infile = 1;
   SET GLOBAL wait_timeout = 31536000;
   SET GLOBAL interactive_timeout = 31536000;
   SET GLOBAL net_read_timeout = 1200;
   SET GLOBAL net_write_timeout = 1200;
   SET GLOBAL max_allowed_packet = 1073741824;
   ```

### Code changes needed in `sqlConnector.py`
1. Update `host`, `user`, `password`, and `database` in `dbConnect` (from your Workbench setup)
2. Update `hospitalsDatasetFilePath` to point to your local `hospitals.csv`
3. Update `hospitalPricesDatasetFilePath` to point to your local `hospital_prices.csv`
4. Save and run: `indexing.py`, `sharding.py`, `partitioning.py`, `caching.py`

## Running each technique

| Technique | Steps |
|---|---|
| **Indexing** | 1. Run `sqlConnector.py` to connect, create, and load tables.<br>2. Run `indexing.py` to execute the queries in `queries.py` and view execution times. |
| **Caching** | 1. Run `sqlConnectorCaching.py` to connect and create the cache table.<br>2. Run `Caching.py` to execute the queries and view execution times. |
| **Range Partitioning** | 1. Run `sqlConnectorRangePartitioning.py` to create tables and partitions.<br>2. Run `rangePartitioning.py` to execute the queries and view execution times. |
| **Hash Partitioning** | 1. Run `sqlConnectorHashPartitioning.py` to create tables and partitions.<br>2. Run `hashPartitioning.py` to execute the queries and view execution times. |
| **Sharding** | 1. Create databases `hospitals_shard_1`, `hospitals_shard_2`, `hospitals_shard_3`.<br>2. Run `sqlConnectorSharding.py` to connect, create tables, execute queries, and calculate execution time. |

## Results

Average execution time across three benchmark queries, by technique:

| Technique | Avg. Execution Time |
|---|---|
| Hash Partitioning | 0.0014s |
| Caching | 0.0036s |
| Indexing | 0.019s |
| Sharding | 0.650s |
| Range Partitioning | 2.86s |

## Key findings

1. **Hash partitioning and caching** were the fastest overall — both avoid scanning irrelevant data: hash partitioning by evenly distributing rows across partitions, and caching by serving repeated queries directly from memory.
2. **Indexing** offered solid, low-complexity gains for structured lookups without the overhead of managing partitions or shards.
3. **Range partitioning** was the slowest here because the benchmark queries didn't align cleanly with the partition boundaries, causing multiple partitions to be scanned — a reminder that range partitioning only pays off when queries target specific ranges.
4. **Sharding** offered the best horizontal scalability and fault tolerance for very large datasets, at the cost of implementation complexity and cross-shard query overhead.

Overall, the right technique depends heavily on workload characteristics, query patterns, and scalability requirements — there's no single best solution across all cases.

## License
No license specified.
