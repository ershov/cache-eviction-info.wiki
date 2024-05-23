# Cache eviction algorithms info

## Cache eviction algorithms list

| Name | Description | Details |
|:-:|:-|:-|
|<h3><BR>Simple<BR>Eviction Policies<BR></h3>
| **FIFO**<BR>First-In, First-Out | Evicts the oldest entry in the cache first. | [Link](https://en.wikipedia.org/wiki/Cache_replacement_policies#FIFO)
| **CLOCK**<BR>Second Chance | Uses a circular buffer to manage pages, giving each page a second chance before eviction. | [Link](https://en.wikipedia.org/wiki/Page_replacement_algorithm#Clock)
| **Double Clock** | An extension of the CLOCK algorithm with two clock hands for improved performance. | [Link](https://en.wikipedia.org/wiki/Page_replacement_algorithm#Clock_pro)
| **n-bit clock** | Enhances the CLOCK algorithm by using multiple reference bits. | [Link](https://en.wikipedia.org/wiki/Page_replacement_algorithm#N-bit_clock)
|<h3><BR>Frequency-Based<BR>Policies<BR></h3>
| **LFU**<BR>Least Frequently Used | Evicts the least frequently accessed item. | [Link](https://en.wikipedia.org/wiki/Cache_replacement_policies#LFU)
| **TinyLFU** | An optimized version of LFU for small cache sizes.
| **W-TinyLFU** | A weighted version of TinyLFU for better performance.
|<h3><BR>Recency-Based<BR>Policies<BR></h3>
| **LRU**<BR>Least Recently Used | Evicts the least recently accessed item first. | [Link](https://en.wikipedia.org/wiki/Cache_replacement_policies#LRU)
| **Segmented LRU** | Divides the cache into segments to optimize replacement decisions. | [Link](https://en.wikipedia.org/wiki/Cache_replacement_policies#Segmented_LRU)
| **Multi-generational LRU** | An extension of LRU to manage items across multiple generations. | [Link](https://en.wikipedia.org/wiki/Cache_replacement_policies#Multi-generational_LRU)
|<h3><BR>Combined<BR>Recency and Frequency<BR>Policies<BR></h3>
| **LRFU**<BR>Least Recently/Frequently Used | Combines LRU and LFU to balance recency and frequency.
| **LRU-K** | A generalization of LRU that keeps track of the last K references to each item.
| **LFUDA**<BR>Least Frequently Used with Dynamic Aging | Adjusts frequency counts over time to favor more recently used items. | [Link](https://en.wikipedia.org/wiki/Cache_replacement_policies#LFUDA)
|<h3><BR>Adaptive and Learning-Based<BR>Policies<BR></h3>
| **2Q**<BR>Two Queues | A two-level cache replacement algorithm to improve hit rates. | [Link](https://en.wikipedia.org/wiki/2Q)
| **ARC**<BR>Adaptive Replacement Cache | Balances between recency and frequency by maintaining two lists for recent and frequently accessed items. | [Link](https://en.wikipedia.org/wiki/Adaptive_replacement_cache)
| **CAR**<BR>Clock with Adaptive Replacement policy | An extension of the CLOCK algorithm combined with ARC principles. | [Link](https://en.wikipedia.org/wiki/Clock_with_adaptive_replacement)
| **CLOCK-Pro** | An enhancement of the CLOCK algorithm that considers both recency and frequency.
| **LeCaR**<BR>Learning Cache Replacement | Uses reinforcement learning to improve cache replacement decisions.
| **Dueling Clock** | An adaptive algorithm that dynamically selects between multiple eviction policies based on their performance.
| **GD-Wheel** | Generalized Dueling Wheels combine multiple cache eviction policies in a hierarchical structure to adapt dynamically.
| **LHD**<BR>Learning Hierarchical Distribution | Uses machine learning to adaptively manage cache replacement.
| **Q-LRU** | A hybrid of LRU and LFU that uses Q-learning to dynamically adapt the cache replacement policy.
|<h3><BR>Hierarchical and Segmented<BR>Policies<BR></h3>
| **SLRU**<BR>Segmented LRU | A variant of LRU that segments the cache for better performance. | [Link](https://en.wikipedia.org/wiki/Cache_replacement_policies#SLRU)
| **MQ**<BR>Multi-Queue | Maintains multiple queues to manage cache entries based on access patterns.
| **S3FIFO** | An advanced FIFO variant with additional sampling strategies.
| **CACHEUS** | A hierarchical web cache architecture designed to minimize latency.
|<h3><BR>Energy Efficient<BR>Policies<BR></h3>
| **EE-LRU**<BR>Energy Efficient LRU | Optimizes LRU for energy efficiency in cache replacement.
|<h3><BR>Specialized Policies<BR></h3>
| **FRD**<BR>Filtering-based Buffer Cache | Aims to improve buffer cache performance by filtering data based on access patterns.
| **LP-FIFO**<BR>Least Priority FIFO | Combines FIFO with priority levels to manage cache entries.
| **QD-LP-FIFO**<BR>Queue and Priority-Based FIFO | Enhances LP-FIFO with additional queue management for better performance.
| **LIRS**<BR>Low Inter-reference Recency Set | Improves cache hit rates by managing inter-reference recency.
| **LIRS2** | An enhanced version of LIRS for better performance.
| **LRFU**<BR>Least Recently/Frequently Used | Combines LRU and LFU to balance recency and frequency.
| **TinyLFU with Segmentation**<BR>W-TinyLFU-S | Combines TinyLFU with segmentation to improve performance in specific workload scenarios.
| **ARC++** | An enhanced version of ARC with additional adaptive mechanisms.
| **MicroARC** | A micro-optimized version of ARC designed for smaller cache sizes.
| **Sampled** | Uses sampling techniques to improve cache eviction decisions.
|<h3><BR>Ideal</h3>
| **Belady’s Algorithm**<BR>Optimal Page Replacement | An ideal algorithm that evicts the page that will not be used for the longest period of time in the future. | [Link](https://en.wikipedia.org/wiki/Belady%27s_minimal_page_replacement_policy)

## Links

* https://s3fifo.com/
* https://s3fifo.com/blog/2023/06/01/fifo-is-better-than-lru-the-power-of-lazy-promotion-and-quick-demotion/
* https://github.com/ben-manes/caffeine/wiki/Efficiency
* https://github.com/ben-manes/caffeine/blob/master/simulator/src/main/java/com/github/benmanes/caffeine/cache/simulator/policy/adaptive/ArcPolicy.java (and other files in this and adjacent directories)
* https://github.com/memcached/memcached/pull/97/files
* https://flak.tedunangst.com/post/2Q-buffer-cache-algorithm
* https://github.com/cacheMon/libCacheSim?tab=readme-ov-file
* [A Buffer Cache Design for Global Ordering and Parallel Processing in the WAFL File System](https://drive.google.com/file/d/1TQvogbONY-QUhrp9Ztom-lB6VjJiyFc7/view)
