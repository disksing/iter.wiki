### Non-modifying sequence operations
|Function|Description|
|:-|:-|
|[AllOf](https://godoc.org/github.com/disksing/iter#AllOf) [AnyOf](https://godoc.org/github.com/disksing/iter#AnyOf) [NoneOf](https://godoc.org/github.com/disksing/iter#NoneOf)|checks if a predicate is true for all, any or none of the elements in a range|
|[ForEach](https://godoc.org/github.com/disksing/iter#ForEach)|applies a function to a range of elements|
|[ForEachN](https://godoc.org/github.com/disksing/iter#ForEachN)|applies a function object to the first n elements of a sequence|
|[Count](https://godoc.org/github.com/disksing/iter#Count) [CountIf](https://godoc.org/github.com/disksing/iter#CountIf)|returns the number of elements satisfying specific criteria|
|[Mismatch](https://godoc.org/github.com/disksing/iter#Mismatch) [MismatchBy](https://godoc.org/github.com/disksing/iter#MismatchBy)|finds the first position where two ranges differ|
|[Find](https://godoc.org/github.com/disksing/iter#Find) [FindIf](https://godoc.org/github.com/disksing/iter#FindIf) [FindIfNot](https://godoc.org/github.com/disksing/iter#FindIfNot)|finds the first element satisfying specific criteria|
|[FindEnd](https://godoc.org/github.com/disksing/iter#FindEnd) [FindEndBy](https://godoc.org/github.com/disksing/iter#FindEndBy)|finds the last sequence of elements in a certain range|
|[FindFirstOf](https://godoc.org/github.com/disksing/iter#FindFirstOf) [FindFirstOfBy](https://godoc.org/github.com/disksing/iter#FindFirstOfBy)|searches for any one of a set of elements|
|[AdjacentFind](https://godoc.org/github.com/disksing/iter#AdjacentFind) [AdjacentFindBy](https://godoc.org/github.com/disksing/iter#AdjacentFindBy)|finds the first two adjacent items that are equal (or satisfy a given predicate)|
|[Search](https://godoc.org/github.com/disksing/iter#Search) [SearchBy](https://godoc.org/github.com/disksing/iter#SearchBy)|searches for a range of elements|
|[SearchN](https://godoc.org/github.com/disksing/iter#SearchN) [SearchNBy](https://godoc.org/github.com/disksing/iter#SearchNBy)|searches a range for a number of consecutive copies of an element|

### Modifying sequence operations
|Function|Description|
|:-|:-|
|[Copy](https://godoc.org/github.com/disksing/iter#Copy) [CopyIf](https://godoc.org/github.com/disksing/iter#CopyIf)|copies a range of elements to a new location|
|[CopyN](https://godoc.org/github.com/disksing/iter#CopyN)|copies a number of elements to a new location|
|[CopyBackward](https://godoc.org/github.com/disksing/iter#CopyBackward)|copies a range of elements in backwards order|
|[Fill](https://godoc.org/github.com/disksing/iter#Fill)|copy-assigns the given value to every element in a range|
|[FillN](https://godoc.org/github.com/disksing/iter#FillN)|copy-assigns the given value to N elements in a range|
|[Transform](https://godoc.org/github.com/disksing/iter#Transform) [TransformBinary](https://godoc.org/github.com/disksing/iter#TransformBinary)|applies a function to a range of elements, storing results in a destination range|
|[Generate](https://godoc.org/github.com/disksing/iter#Generate)|assigns the results of successive function calls to every element in a range|
|[GenerateN](https://godoc.org/github.com/disksing/iter#GenerateN)|assigns the results of successive function calls to N elements in a range|
|[Remove](https://godoc.org/github.com/disksing/iter#Remove) [RemoveIf](https://godoc.org/github.com/disksing/iter#RemoveIf)|removes elements satisfying specific criteria|
|[RemoveCopy](https://godoc.org/github.com/disksing/iter#RemoveCopy) [RemoveCopyIf](https://godoc.org/github.com/disksing/iter#RemoveCopyIf)|copies a range of elements omitting those that satisfy specific criteria|
|[Replace](https://godoc.org/github.com/disksing/iter#Replace) [ReplaceIf](https://godoc.org/github.com/disksing/iter#ReplaceIf)|replaces all values satisfying specific criteria with another value|
|[ReplaceCopy](https://godoc.org/github.com/disksing/iter#ReplaceCopy) [ReplaceCopyIf](https://godoc.org/github.com/disksing/iter#ReplaceCopyIf)|copies a range, replacing elements satisfying specific criteria with another value|
|[Swap](https://godoc.org/github.com/disksing/iter#Swap)|swaps the values of two iterators|
|[SwapRanges](https://godoc.org/github.com/disksing/iter#SwapRanges)|swaps two ranges of elements|
|[Reverse](https://godoc.org/github.com/disksing/iter#Reverse)|reverses the order of elements in a range|
|[ReverseCopy](https://godoc.org/github.com/disksing/iter#ReverseCopy)|creates a copy of a range that is reversed|
|[Rotate](https://godoc.org/github.com/disksing/iter#Rotate)|rotates the order of elements in a range|
|[RotateCopy](https://godoc.org/github.com/disksing/iter#RotateCopy)|copies and rotate a range of elements|
|[Shuffle](https://godoc.org/github.com/disksing/iter#Shuffle)|randomly re-orders elements in a range|
|[Sample](https://godoc.org/github.com/disksing/iter#Sample)|selects n random elements from a sequence|
|[Unique](https://godoc.org/github.com/disksing/iter#Unique) [UniqueIf](https://godoc.org/github.com/disksing/iter#UniqueIf)|removes consecutive duplicate elements in a range|
|[UniqueCopy](https://godoc.org/github.com/disksing/iter#UniqueCopy) [UniqueCopyIf](https://godoc.org/github.com/disksing/iter#UniqueCopyIf)|creates a copy of some range of elements that contains no consecutive duplicates|

### Partitioning operations
|Function|Description|
|:-|:-|
|[IsPartitioned](https://godoc.org/github.com/disksing/iter#IsPartitioned)|determines if the range is partitioned by the given predicate|
|[Partition](https://godoc.org/github.com/disksing/iter#Partition)|divides a range of elements into two groups|
|[PartitionCopy](https://godoc.org/github.com/disksing/iter#PartitionCopy)|copies a range dividing the elements into two groups|
|[StablePartition](https://godoc.org/github.com/disksing/iter#StablePartition)|divides elements into two groups while preserving their relative order|
|[PartitionPoint](https://godoc.org/github.com/disksing/iter#PartitionPoint)|locates the partition point of a partitioned range|

### Sorting operations
|Function|Description|
|:-|:-|
|[IsSorted](https://godoc.org/github.com/disksing/iter#IsSorted) [IsSortedBy](https://godoc.org/github.com/disksing/iter#IsSortedBy)|checks whether a range is sorted into ascending order|
|[IsSortedUntil](https://godoc.org/github.com/disksing/iter#IsSortedUntil) [IsSortedUntilBy](https://godoc.org/github.com/disksing/iter#IsSortedUntilBy)|finds the largest sorted subrange|
|[Sort](https://godoc.org/github.com/disksing/iter#Sort) [SortBy](https://godoc.org/github.com/disksing/iter#SortBy)|sorts a range into ascending order|
|[PartialSort](https://godoc.org/github.com/disksing/iter#PartialSort) [PartialSortBy](https://godoc.org/github.com/disksing/iter#PartialSortBy)|sorts the first N elements of a range|
|[PartialSortCopy](https://godoc.org/github.com/disksing/iter#PartialSortCopy) [PartialSortCopyBy](https://godoc.org/github.com/disksing/iter#PartialSortCopyBy)|copies and partially sorts a range of elements|
|[StableSort](https://godoc.org/github.com/disksing/iter#StableSort) [StableSortBy](https://godoc.org/github.com/disksing/iter#StableSortBy)|sorts a range of elements while preserving order between equal elements|
|[NthElement](https://godoc.org/github.com/disksing/iter#NthElement) [NthElementBy](https://godoc.org/github.com/disksing/iter#NthElementBy)|partially sorts the given range making sure that it is partitioned by the given element|

### Binary search operations (on sorted ranges)
|Function|Description|
|:-|:-|
|[LowerBound](https://godoc.org/github.com/disksing/iter#LowerBound) [LowerBoundBy](https://godoc.org/github.com/disksing/iter#LowerBoundBy)|returns an iterator to the first element not less than the given value|
|[UpperBound](https://godoc.org/github.com/disksing/iter#UpperBound) [UpperBoundBy](https://godoc.org/github.com/disksing/iter#UpperBoundBy)|returns an iterator to the first element greater than a certain value|
|[BinarySearch](https://godoc.org/github.com/disksing/iter#BinarySearch) [BinarySearchBy](https://godoc.org/github.com/disksing/iter#BinarySearchBy)|determines if an element exists in a certain range|
|[EqualRange](https://godoc.org/github.com/disksing/iter#EqualRange) [EqualRangeBy](https://godoc.org/github.com/disksing/iter#EqualRangeBy)|returns range of elements matching a specific key|

### Other operations on sorted ranges
|Function|Description|
|:-|:-|
|[Merge](https://godoc.org/github.com/disksing/iter#Merge) [MergeBy](https://godoc.org/github.com/disksing/iter#MergeBy)|merges two sorted ranges|
|[InplaceMerge](https://godoc.org/github.com/disksing/iter#InplaceMerge) [InplaceMergeBy](https://godoc.org/github.com/disksing/iter#InplaceMergeBy)|merges two ordered ranges in-place|

### Set operations (on sorted ranges)
|Function|Description|
|:-|:-|
|[Includes](https://godoc.org/github.com/disksing/iter#Includes) [IncludesBy](https://godoc.org/github.com/disksing/iter#IncludesBy)|returns true if one set is a subset of another|
|[SetDifference](https://godoc.org/github.com/disksing/iter#SetDifference) [SetDifferenceBy](https://godoc.org/github.com/disksing/iter#SetDifferenceBy)|computes the difference between two sets|
|[SetIntersection](https://godoc.org/github.com/disksing/iter#SetIntersection) [SetIntersectionBy](https://godoc.org/github.com/disksing/iter#SetIntersectionBy)|computes the intersection of two sets|
|[SetSymmetricDifference](https://godoc.org/github.com/disksing/iter#SetSymmetricDifference) [SetSymmetricDifferenceBy](https://godoc.org/github.com/disksing/iter#SetSymmetricDifferenceBy)|computes the symmetric difference between two sets|
|[SetUnion](https://godoc.org/github.com/disksing/iter#SetUnion) [SetUnionBy](https://godoc.org/github.com/disksing/iter#SetUnionBy)|computes the union of two sets|

### Heap operations
|Function|Description|
|:-|:-|
|[IsHeap](https://godoc.org/github.com/disksing/iter#IsHeap) [IsHeapBy](https://godoc.org/github.com/disksing/iter#IsHeapBy)|checks if the given range is a max heap|
|[IsHeapUntil](https://godoc.org/github.com/disksing/iter#IsHeapUntil) [IsHeapUntilBy](https://godoc.org/github.com/disksing/iter#IsHeapUntilBy)|finds the largest subrange that is a max heap|
|[MakeHeap](https://godoc.org/github.com/disksing/iter#MakeHeap) [MakeHeapBy](https://godoc.org/github.com/disksing/iter#MakeHeapBy)|creates a max heap out of a range of elements|
|[PushHeap](https://godoc.org/github.com/disksing/iter#PushHeap) [PushHeapBy](https://godoc.org/github.com/disksing/iter#PushHeapBy)|adds an element to a max heap|
|[PopHeap](https://godoc.org/github.com/disksing/iter#PopHeap) [PopHeapBy](https://godoc.org/github.com/disksing/iter#PopHeapBy)|removes the largest element from a max heap|
|[SortHeap](https://godoc.org/github.com/disksing/iter#SortHeap) [SortHeapBy](https://godoc.org/github.com/disksing/iter#SortHeapBy)|turns a max heap into a range of elements sorted in ascending order|

### Minimum/maximum operations
|Function|Description|
|:-|:-|
|[Max](https://godoc.org/github.com/disksing/iter#Max) [MaxBy](https://godoc.org/github.com/disksing/iter#MaxBy)|returns the greater of the given values|
|[MaxElement](https://godoc.org/github.com/disksing/iter#MaxElement) [MaxElementBy](https://godoc.org/github.com/disksing/iter#MaxElementBy)|returns the largest element in a range|
|[Min](https://godoc.org/github.com/disksing/iter#Min) [MinBy](https://godoc.org/github.com/disksing/iter#MinBy)|returns the smaller of the given values|
|[MinElement](https://godoc.org/github.com/disksing/iter#MinElement) [MinElementBy](https://godoc.org/github.com/disksing/iter#MinElementBy)|returns the smallest element in a range|
|[Minmax](https://godoc.org/github.com/disksing/iter#Minmax) [MinmaxBy](https://godoc.org/github.com/disksing/iter#MinmaxBy)|returns the smaller and larger of two elements|
|[MinmaxElement](https://godoc.org/github.com/disksing/iter#MinmaxElement) [MinmaxElementBy](https://godoc.org/github.com/disksing/iter#MinmaxElementBy)|returns the smallest and the largest elements in a range|
|[Clamp](https://godoc.org/github.com/disksing/iter#Clamp) [ClampBy](https://godoc.org/github.com/disksing/iter#ClampBy)|clamps a value between a pair of boundary values|

### Comparison operations
|Function|Description|
|:-|:-|
|[Equal](https://godoc.org/github.com/disksing/iter#Equal) [EqualBy](https://godoc.org/github.com/disksing/iter#EqualBy)|determines if two sets of elements are the same|
|[LexicographicalCompare](https://godoc.org/github.com/disksing/iter#LexicographicalCompare) [LexicographicalCompareBy](https://godoc.org/github.com/disksing/iter#LexicographicalCompareBy)|returns true if one range is lexicographically less than another|
|[LexicographicalCompareThreeWay](https://godoc.org/github.com/disksing/iter#LexicographicalCompareThreeWay) [LexicographicalCompareThreeWayBy](https://godoc.org/github.com/disksing/iter#LexicographicalCompareThreeWayBy)|compares two ranges using three-way comparison|

### Permutation operations
|Function|Description|
|:-|:-|
|[IsPermutation](https://godoc.org/github.com/disksing/iter#IsPermutation) [IsPermutationBy](https://godoc.org/github.com/disksing/iter#IsPermutationBy)|determines if a sequence is a permutation of another sequence|
|[NextPermutation](https://godoc.org/github.com/disksing/iter#NextPermutation) [NextPermutationBy](https://godoc.org/github.com/disksing/iter#NextPermutationBy)|generates the next greater lexicographic permutation of a range of elements|
|[PrevPermutation](https://godoc.org/github.com/disksing/iter#PrevPermutation) [PrevPermutationBy](https://godoc.org/github.com/disksing/iter#PrevPermutationBy)|generates the next smaller lexicographic permutation of a range of elements|

### Numeric operations
|Function|Description|
|:-|:-|
|[Iota](https://godoc.org/github.com/disksing/iter#Iota) [IotaBy](https://godoc.org/github.com/disksing/iter#IotaBy)|fills a range with successive increments of the starting value|
|[Accumulate](https://godoc.org/github.com/disksing/iter#Accumulate) [AccumulateBy](https://godoc.org/github.com/disksing/iter#AccumulateBy)|sums up a range of elements|
|[InnerProduct](https://godoc.org/github.com/disksing/iter#InnerProduct) [InnerProductBy](https://godoc.org/github.com/disksing/iter#InnerProductBy)|computes the inner product of two ranges of elements|
|[AdjacentDifference](https://godoc.org/github.com/disksing/iter#AdjacentDifference) [AdjacentDifferenceBy](https://godoc.org/github.com/disksing/iter#AdjacentDifferenceBy)|computes the differences between adjacent elements in a range|
|[PartialSum](https://godoc.org/github.com/disksing/iter#PartialSum) [PartialSumBy](https://godoc.org/github.com/disksing/iter#PartialSumBy)|computes the partial sum of a range of elements|
|[ExclusiveScan](https://godoc.org/github.com/disksing/iter#ExclusiveScan) [ExclusiveScanBy](https://godoc.org/github.com/disksing/iter#ExclusiveScanBy)|similar to PartialSum, excludes the ith input element from the ith sum|
|[InclusiveScan](https://godoc.org/github.com/disksing/iter#InclusiveScan) [InclusiveScanBy](https://godoc.org/github.com/disksing/iter#InclusiveScanBy)|similar to PartialSum, includes the ith input element in the ith sum|
|[TransformExclusiveScan](https://godoc.org/github.com/disksing/iter#TransformExclusiveScan) [TransformExclusiveScanBy](https://godoc.org/github.com/disksing/iter#TransformExclusiveScanBy)|applies a function, then calculates exclusive scan|
|[TransformInclusiveScan](https://godoc.org/github.com/disksing/iter#TransformInclusiveScan) [TransformInclusiveScanBy](https://godoc.org/github.com/disksing/iter#TransformInclusiveScanBy)|applies a function, then calculates inclusive scan|
