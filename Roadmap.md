# 1.2

Current version is 1.2.1.

## 1.2.2

This release is considered as stabilization release, where essential bugs which affects current production use will be fixed.   This include fixes in PostgreSQL as well.

Should include the following
* All fixes in postgresql 9.3 minor releases
* All fixes for issues in the current product deployment

Branch REL1_2_STABLE, tentative Schedule: Summer, 2015

## 1.2.3

This release is also regarded as a stabilization fix, which include minor fixes of XC, as well as fixes in PG.

Should include the following
* All fixes in postgresql 9.3 minor beyond 1.2.2
* Selected fixes for outstanding bug/issue

Branch REL1_2_STABLE, tentative Schedule: Autumn to winter, 2015

## 1.2.x

We should continue to maintain 1.2 line.   Each release should include all the fixes of later version, as well as later PostgreSQL fix.

# 1.3

This is the first "feature" release, which comes with new features and code restructuring.

Should include the following

* Selected performance improvement such as
 * Merge and Merge/Sort executor node at coordinator, see [#195](https://github.com/postgres-x2/postgres-x2/issues/195).
 * Performance improvement in coordinator <--> datanode data transfer.
See [#52](https://github.com/postgres-x2/postgres-x2/issues/52) and [#185](https://github.com/postgres-x2/postgres-x2/issues/185).
* Pooler deadlock resolution, especially DDL and DML are issued from more than one coordinator at the same time.  See [#140](https://github.com/postgres-x2/postgres-x2/issues/140), [#141](https://github.com/postgres-x2/postgres-x2/issues/141), [#142](https://github.com/postgres-x2/postgres-x2/issues/142).
* Subtransaction, needed for full support of plpgsql and other server side function.  See [#39](https://github.com/postgres-x2/postgres-x2/issues/39), [#137](https://github.com/postgres-x2/postgres-x2/issues/137), [#191](https://github.com/postgres-x2/postgres-x2/issues/191).
* View improvement (see [#17](https://github.com/postgres-x2/postgres-x2/issues/17), [#20](https://github.com/postgres-x2/postgres-x2/issues/20), [#102](https://github.com/postgres-x2/postgres-x2/issues/102) and [#104](https://github.com/postgres-x2/postgres-x2/issues/104)).
* Table-specific primary node (see [issue #19](https://github.com/postgres-x2/postgres-x2/issues/19))
* Logical replicated node for simpler HA.
* Load balancing.
* Initial integrated HA.
* Initial cluster operation API.  See [issue #211](https://github.com/postgres-x2/postgres-x2/issues/211).
* Fixes

PostgreSQL major merge should be a candidate but may not necessary.

Schedule: Late 2016?

# 1.4

This is the second "feature" release.

Candidate of the feature will be as follows:

* Symmetric transaction management architecture: remove GTM/GTM proxy
* Clock-based global transaction management
* Support of wide area network (WAN)
* Improve query optimization including CTE and window functions (important for analytic workload).  See [#53](https://github.com/postgres-x2/postgres-x2/issues/53).
* Global constraint, see [#42](https://github.com/postgres-x2/postgres-x2/issues/42).
* Integrated HA.
* Cluster operation API. See [issue #211](https://github.com/postgres-x2/postgres-x2/issues/211).
* Multiple and cascaded slaves through pgxc_ctl.

PostgreSQL major merge should be a candidate but may not necessary.

Schedule: Late 2017?