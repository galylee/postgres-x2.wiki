# Bugfix
We need to fix all of the issues for 1.2.2 milestone
https://github.com/postgres-x2/postgres-x2/milestones/1.2.2

# Testing
## Build Farm

### Continuous Intergration(CI)
* Jenkis: http://115.236.18.238:20222/jenkins/login?from=/jenkins
we will add more functionality later

## Data consistent testing
Recently, the data consistency problem is serious, we need to develope some test suites to make sure data in all nodes are consistent. 

One idea is to have a simple bank simulation, there is one account table which has balance and account number, and do the money transfer between accounts for a long time, and check the total balance regularly to make sure it is not changed.

Another idea is to create a cluster with 2 coordinators and 3 datanodes, in client, two threads issue many DDL to coordinator seperately, and check the consistent of system catalog.

## new cluster testing framework
We need to create a new testing framework like the ISOLATION test in regression test.  

First we need the cluster infrastructure, the infrastructure can create any configuration of the cluster like 
<pre><code>
  testCluster = createX2Cluster(coordinator number, datanode number);
  testCluster->init()
  testCluster->run()
</code></pre>
After we had this framework, we can develope testcases. For example, we can create a testing for data inconsistent:
<pre><code>
  TestDataConsistency()
  {
        testCluster = createX2Cluster(coordinator number, datanode number);
        testCluster->init()
        testCluster->run()

        initBankSimulation()
        transferMoneyBetweenAccounts()//for some time
        checkbalance()
  }
</code></pre>
## perfromance testing
* dbt-1
* pgbench
* dbt-3
* tpc-H

we need to conduct more performance testing to verify the performance bottleneck, we need to make some plan to test the performance

# Tools and Utillity
## rpm
we need the rpm package before we release 1.2.2
## docker image
docker image can enable users install the cluster in a less painful process, docker image is a good way to lower down the barrier to use our product. Also we may need the ultility to help users to deploy the cluster to AWS or other cloud platform.
## Scripts
* installer and monitoring scripts
* HA scripts
* Backup scripts
## trouble shooting and problem tracing
Now the trouble shooting is difficult, we may need some tools to help trouble shooting.

# Documentation
* installation tutorial
I am working in a installation tutorial, this will help the users install the product easily.

* pgxc_ctl tutorial
pgxc_clt is difficult to understand and configure, we need a tutorial to make it easy for users.

* contribution guide
Have a contribution guide for github code submition

Currently the document is difficult for reading, I think we need to seperate the content from PostgreSQL reference, make a standalone document for Postgres-X2.

# Community
* we still need to work more on the community goverence model.
* Merge XL code
* The Postgres-X2 conference 2015 is planned to hold in September 10, in Beijing China