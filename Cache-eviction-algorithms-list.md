# Cache eviction algorithms info

## Cache eviction algorithms list

### Simple Eviction Policies
* **FIFO (First-In, First-Out)**:
   - Evicts the oldest entry in the cache first.
   - [Detailed Description](https://en.wikipedia.org/wiki/Cache_replacement_policies#FIFO)

* **CLOCK (Second Chance)**:
   - Uses a circular buffer to manage pages, giving each page a second chance before eviction.
   - [Detailed Description](https://en.wikipedia.org/wiki/Page_replacement_algorithm#Clock)

* **Double Clock**:
   - An extension of the CLOCK algorithm with two clock hands for improved performance.
   - [Detailed Description](https://en.wikipedia.org/wiki/Page_replacement_algorithm#Clock_pro)

* **n-bit clock**:
   - Enhances the CLOCK algorithm by using multiple reference bits.
   - [Detailed Description](https://en.wikipedia.org/wiki/Page_replacement_algorithm#N-bit_clock)

### Frequency-Based Policies
* **LFU (Least Frequently Used)**:
   - Evicts the least frequently accessed item.
   - [Detailed Description](https://en.wikipedia.org/wiki/Cache_replacement_policies#LFU)

* **TinyLFU**:
   - An optimized version of LFU for small cache sizes.

* **W-TinyLFU**:
   - A weighted version of TinyLFU for better performance.

### Recency-Based Policies
* **LRU (Least Recently Used)**:
   - Evicts the least recently accessed item first.
   - [Detailed Description](https://en.wikipedia.org/wiki/Cache_replacement_policies#LRU)

* **Segmented LRU**:
   - Divides the cache into segments to optimize replacement decisions.
   - [Detailed Description](https://en.wikipedia.org/wiki/Cache_replacement_policies#Segmented_LRU)

* **Multi-generational LRU**:
    - An extension of LRU to manage items across multiple generations.
    - [Detailed Description](https://en.wikipedia.org/wiki/Cache_replacement_policies#Multi-generational_LRU)

### Combined Recency and Frequency Policies
* **LRFU (Least Recently/Frequently Used)**:
    - Combines LRU and LFU to balance recency and frequency.

* **LRU-K**:
    - A generalization of LRU that keeps track of the last K references to each item.

* **LFUDA (Least Frequently Used with Dynamic Aging)**:
    - Adjusts frequency counts over time to favor more recently used items.
    - [Detailed Description](https://en.wikipedia.org/wiki/Cache_replacement_policies#LFUDA)

### Adaptive and Learning-Based Policies
* **2Q (Two Queues)**:
    - A two-level cache replacement algorithm to improve hit rates.
    - [Detailed Description](https://en.wikipedia.org/wiki/2Q)

* **ARC (Adaptive Replacement Cache)**:
    - Balances between recency and frequency by maintaining two lists for recent and frequently accessed items.
    - [Detailed Description](https://en.wikipedia.org/wiki/Adaptive_replacement_cache)

* **CAR (Clock with Adaptive Replacement policy)**:
    - An extension of the CLOCK algorithm combined with ARC principles.
    - [Detailed Description](https://en.wikipedia.org/wiki/Clock_with_adaptive_replacement)

* **CLOCK-Pro**:
    - An enhancement of the CLOCK algorithm that considers both recency and frequency.

* **LeCaR (Learning Cache Replacement)**:
    - Uses reinforcement learning to improve cache replacement decisions.

* **Dueling Clock**:
    - An adaptive algorithm that dynamically selects between multiple eviction policies based on their performance.

* **GD-Wheel**:
    - Generalized Dueling Wheels combine multiple cache eviction policies in a hierarchical structure to adapt dynamically.

* **LHD (Learning Hierarchical Distribution)**:
    - Uses machine learning to adaptively manage cache replacement.

* **Q-LRU**:
    - A hybrid of LRU and LFU that uses Q-learning to dynamically adapt the cache replacement policy.

### Hierarchical and Segmented Policies
* **SLRU (Segmented LRU)**:
    - A variant of LRU that segments the cache for better performance.
    - [Detailed Description](https://en.wikipedia.org/wiki/Cache_replacement_policies#SLRU)

* **MQ (Multi-Queue)**:
    - Maintains multiple queues to manage cache entries based on access patterns.

* **S3FIFO**:
    - An advanced FIFO variant with additional sampling strategies.

* **CACHEUS**:
    - A hierarchical web cache architecture designed to minimize latency.

### Energy Efficient Policies
* **EE-LRU (Energy Efficient LRU)**:
    - Optimizes LRU for energy efficiency in cache replacement.

### Specialized Policies
* **FRD (Filtering-based Buffer Cache)**:
    - Aims to improve buffer cache performance by filtering data based on access patterns.

* **LP-FIFO (Least Priority FIFO)**:
    - Combines FIFO with priority levels to manage cache entries.

* **QD-LP-FIFO (Queue and Priority-Based FIFO)**:
    - Enhances LP-FIFO with additional queue management for better performance.

* **LIRS (Low Inter-reference Recency Set)**:
    - Improves cache hit rates by managing inter-reference recency.

* **LIRS2**:
    - An enhanced version of LIRS for better performance.

* **LRFU (Least Recently/Frequently Used)**:
    - Combines LRU and LFU to balance recency and frequency.

* **TinyLFU with Segmentation (W-TinyLFU-S)**:
    - Combines TinyLFU with segmentation to improve performance in specific workload scenarios.

* **ARC++**:
    - An enhanced version of ARC with additional adaptive mechanisms.

* **MicroARC**:
    - A micro-optimized version of ARC designed for smaller cache sizes.

* **Sampled**:
    - Uses sampling techniques to improve cache eviction decisions.

* **Belady’s Algorithm (Optimal Page Replacement)**:
    - An ideal algorithm that evicts the page that will not be used for the longest period of time in the future.
    - [Detailed Description](https://en.wikipedia.org/wiki/Belady%27s_minimal_page_replacement_policy)

## Links

* https://s3fifo.com/
* https://s3fifo.com/blog/2023/06/01/fifo-is-better-than-lru-the-power-of-lazy-promotion-and-quick-demotion/
* https://github.com/ben-manes/caffeine/wiki/Efficiency
* https://github.com/ben-manes/caffeine/blob/master/simulator/src/main/java/com/github/benmanes/caffeine/cache/simulator/policy/adaptive/ArcPolicy.java (and other files in this and adjacent directories)
* https://github.com/memcached/memcached/pull/97/files
* https://flak.tedunangst.com/post/2Q-buffer-cache-algorithm
* https://github.com/cacheMon/libCacheSim?tab=readme-ov-file
* [A Buffer Cache Design for Global Ordering and Parallel Processing in the WAFL File System](https://drive.google.com/file/d/1TQvogbONY-QUhrp9Ztom-lB6VjJiyFc7/view)
