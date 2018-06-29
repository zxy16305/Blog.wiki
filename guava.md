本篇对 [guava wiki内容](https://github.com/google/guava/wiki) 中所学部分做下记录，方便之后的查阅
## 容器拓展
1. 不可变集合(Immutable collections)
2. 容器新类型 
    1. 可重复的set(Multiset)/map(Multimap)
    2. 双向map(BiMap)[k-v可翻转]
    3. 取值范围的set(RangeSet)/map(RangeMap) [如 (0,1] 这个概念] 
    3. Table [两个k对应一个v]
4. 图类型(Graph)
    1. Graph 
    2. ValueGraph [连线带有一个值]
    3. NetWork [连线带有一个对象]
> 介绍另外两个graph库 [JUNG](http://jung.sourceforge.net/) && [JGraphT](https://jgrapht.org/)
## 缓存