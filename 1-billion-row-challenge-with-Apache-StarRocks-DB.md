StarRocks
Setup local StarRocks
How do I load a local file into a StarRocks database?.

I have used clickbench scripts to do peform this test. StarRocks is installed configured and run locally with help of instruction given here => https://github.com/ClickHouse/ClickBench/tree/main/starrocks

DataSet: is created using instructions https://hubertdulay.substack.com/p/1-billion-row-challenge-in-apache
Only part from above link that is useful is given below:
To run this generator, you’ll need Java 21, and the easiest way to get it is using sdkman, which Robin suggests in his version of 1BRC.
$ sdk install java 21.0.1-zulu
$ sdk use java 21.0.1-zulu
Generate a One Billion Record CSV
These steps were taken from Gunnar’s GitHub repo.
Build the project using Apache Maven:

$ ./mvnw clean verify
Create the measurements file with 1B rows (just once):

$ ./create_measurements.sh 1000000000
This will take a few minutes. Attention: the generated file has a size of appr

Once data is ready and placed under starrocks dir you can run 1bltest.sh and it take 10-15 mins time to run e2e which includes downloading binary, config 1 fe and 1 be, load data set and run sql.

Data Load time 900 secs.

The query took 6secs!

<iframe src="https://www.linkedin.com/embed/feed/update/urn:li:share:7149072270211125248" height="550" width="504" frameborder="0" allowfullscreen="" title="Embedded post"></iframe>

Alert: the above is NOT a benchmark! The test is done with default installations of both databases and NO optimization. The blog only shows the technical viability of the solution.