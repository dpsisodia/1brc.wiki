StarRocks to query 1 billion dataset

How do I load a local file into a StarRocks database?

I have used clickbench scripts to do perform this test. StarRocks is installed configured and run locally with help of instruction given here => https://github.com/ClickHouse/ClickBench/tree/main/starrocks

Generating DataSet: is created using instructions https://hubertdulay.substack.com/p/1-billion-row-challenge-in-apache. README has more details.

Once data is ready and placed under starrocks dir. You can now run test. Script takes 10-15 mins time to run e2e which includes downloading binary, config 1 fe and 1 be, load dataset and run sql.

Data Load time 900 secs.
The query took 6secs!

Alert: the above is NOT a benchmark! The test is done with default installations of both databases and NO optimization. The blog only shows the technical viability of the solution.