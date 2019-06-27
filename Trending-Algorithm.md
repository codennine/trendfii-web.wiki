https://www.quora.com/How-should-I-create-a-trending-algorithm

Basic tending system works based on #tag and its count e.g. how many times it has been shared in particular geography,You can go with Heap data structure when designing such system, say for example you wanna find out the top k trending keywords in you application/website,you can create heap of  k #tag based on count (its should be max-heap).

Algorithm:
Create max heap of size k. Time to build the heap will be O(k).
For every new #tag compare its count with existing root (#tag) count if its greater then root count , replace root with this node (#tag, count) and call heapify to maintain the max-heap property. Heapify will take O(logk) time.
Sort the heap if you're interested in ordering, it will take O(klogk) to sort the heap.                                                                                                                 
At any time t heap will only contain the top k trending keywords.

-----------

There are multiple similar problems to this eg: top trending items in e-commerce, top posts for given hastag based on likes - Instagram, top tweets (Twitter stores tweets feeds for each user in redis cache)
There are multiple things we need to consider while designing such system :

Required timeframe/window eg: last 24 hrs, 1 day, 7 days etc. Would help in eviction of the data.
Need to make sure there are no duplicated data generated from the same user. Eg: Same user trying to share/upvotes given post multiple time.
No of trending items to display.
Check if it required to maintain trending item for multiple group/categories.
Read-write ratio, we can use redis with master-slave. If data is too huge, can shard it, and use distributed caching form of it. (Need to make use of consistent hashing so there will minimal data migration on adding/removing nodes in sharded cluster)
Now let’s discuss the solution :

We would need to store result in cache data store, so we can use redis data store to store top trending items. This would help in quickly displaying data to end users.
Publish an event for each share/upvote, downvote to message broker eg: kafka so that we can scale it horizontally on multiple nodes as userbase would be huge for this kind of system. And once we compute the result for each event, need to store it into cache.
Redis allows to store hashs(key, value which can be sorted on value). We can rely on using zset of redis to maintain top result based on value. Would need to maintain zset for each article on redis. It doesn’t require you to write any extra logic at application side. On processing of each event, we just need to update the count for given article in zset. And we can get top k article using ZRANG of redis for given group.
Or store key, list(of articles ids) for each group in redis, which need to be re-computed each time we get an event from user for given article. This can be done by using max heap of k size where k is the no of top trending item to calculate. It take o(k) to build heap of size k. On processing of an event, needs to perform heapify operation if required, and then store/update list of sorted items in redis for each group.
To avoid duplication of same action from the user, can use redis key, set<user id>, which can determine whether given user has performed the action or not.
Need to have a scheduler which would clear redis data(before given timeframe).