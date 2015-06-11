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
  testCluster = createX2Cluster(coordinator number, datanode number);
  testCluster->init()
  testCluster->run()
After we had this framework, we can develope testcases. For example, we can create a testing for data inconsistent:
  TestDataConsistency()
  {
        testCluster = createX2Cluster(coordinator number, datanode number);
        testCluster->init()
        testCluster->run()

        initBankSimulation()
        transferMoneyBetweenAccounts()//for some time
        checkbalance()
  }

## perfromance testing
* dbt-1
* pgbench
* dbt-3
* tpc-H
we need to conduct more performance testing to verify the performance bottleneck, we need to make some plan to test the performance

# Tools and Utillity
## rpm
## docker image
## installer and monitoring scripts
## HA scripts
## Backup scripts
## trouble shooting and problem tracing

# Documentation
## installation tutorial
## pgxc_ctl tutorial
## contribution guide
Currently the document is difficult for reading, I think we need to seperate the content from PostgreSQL reference, make a standalone document for Postgres-X2.

# Community
* we still need to work more on the community goverence model.
* Merge XL code
* The Postgres-X2 conference 2015 is planned to hold in September 10, in Beijing China