# 1.2

Current version is 1.2.1.

## 1.2.2
Should include the following
* All fixes in postgresql 9.3 minor releases
* All fixes for issues in the current product deployment

Branch REL1_2_STABLE, tentative Schedule: Summer, 2015

## 1.2.3
Should include the following
* All fixes in postgresql 9.3 minor beyond 1.2.2
* Selected fixes for outstanding bug/issue

Branch REL1_2_STABLE, tentative Schedule: Autumn to winter, 2015

## 1.2.x

Should include all the fixes of later version, as well as later PostgreSQL fix.

# 1.3

Should include the following

* Selected performance improvement such as
 * Merge and Merge/Sort executor node at coordinator
 * Performance improvement in coordinator <--> datanode data transfer
* Subtransaction, needed for full support of plpgsql and other server side function.
* View improvement (see [#17](https://github.com/postgres-x2/postgres-x2/issues/17) and [#20](https://github.com/postgres-x2/postgres-x2/issues/20)).
* Table-specific primary node (see [issue #19](https://github.com/postgres-x2/postgres-x2/issues/19))
* Fixes

PostgreSQL major merge should be a candidate but may not necessary.

Schedule: Late 2016?

# 1.4

Candidate of the feature will be as follows:

* Symmetric transaction management architecture: remove GTM/GTM proxy
* Clock-based global transaction management
* Support of wide area network (WAN)
* Improve query optimization including CTE and window functions (important for analytic workload)
* Global constraint

PostgreSQL major merge should be a candidate but may not necessary.

Schedule: Late 2017?