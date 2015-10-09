https://github.com/apache/nifi-site

Questions:
1. Is NiFi a push model only?  How would that impact us?

2. The other big question that needs to be addressed is if our data sources
have the capability to push data changes through nifi. Will our data
sources be able to query for new/changed data records (even when they
are not being explicitly requested)? Can the data sources handle/permit
full data export?

3. How easy to make our own processor?

4. Can we have processors that run SPARQL operations directly in a triplestore, one chaining to another, without serializing and deserializing between them?  Mimic test 0035.  http://www.nifi.rocks/apache-nifi-processors/#PutSQL

5. Resource intensive?

6. Can NiFi do dependency-driven processor invocation?

7. What happens if NiFi processors are on different servers?  What gets serialized/deserialized and how?

8. Can we use NiFi to accomplish caching?   Need to define a shim processor to do caching between processors?

9. How would we align with EC6 / node.js if using NiFi?


## Thoughts on strategy

To de-risk, we could implement in stages:

1. We could implement only push.  Leave pull (or lazy processing) until later.

2. Write a shim processor that keeps track of whether the source input has changed and which records have changed.

3. We could force users to specify filter rules for data subsets from the sources.  Leave upstream parameter passing until later.   

4. Pass parameters upstream using a parallel sequence of NiFi processors going the opposite direction.  This would allow users to specify the filter rules in terms of the target (normalized) data model rather than the source data models.


