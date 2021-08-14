//[chnn-library](../../../index.md)/[we.rashchenko.utils](../index.md)/[BestN](index.md)

# BestN

[jvm]\
open class [BestN](index.md)<[T](index.md)>(**n**: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), **comparator**: [Comparator](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html)<[T](index.md)>) : [AlwaysSorted](../-always-sorted/index.md)<[T](index.md)> 

AlwaysSorted Collection with limited capacity. If there is no vacant space left, and you are trying to add more it removes the least element.

## Constructors

| | |
|---|---|
| [BestN](-best-n.md) | [jvm]<br>fun <[T](index.md)> [BestN](-best-n.md)(n: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), comparator: [Comparator](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html)<[T](index.md)>) |

## Functions

| Name | Summary |
|---|---|
| [add](add.md) | [jvm]<br>open override fun [add](add.md)(element: [T](index.md)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [addAll](../-always-sorted/add-all.md) | [jvm]<br>open override fun [addAll](../-always-sorted/add-all.md)(elements: [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html)<[T](index.md)>): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [clear](../-always-sorted/clear.md) | [jvm]<br>open override fun [clear](../-always-sorted/clear.md)() |
| [comparator](../-always-sorted/comparator.md) | [jvm]<br>fun [comparator](../-always-sorted/comparator.md)(): [Comparator](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html)<[T](index.md)> |
| [contains](../-always-sorted/contains.md) | [jvm]<br>open operator override fun [contains](../-always-sorted/contains.md)(element: [T](index.md)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [containsAll](../-always-sorted/contains-all.md) | [jvm]<br>open override fun [containsAll](../-always-sorted/contains-all.md)(elements: [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html)<[T](index.md)>): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [forEach](index.md#1532301601%2FFunctions%2F-1216412040) | [jvm]<br>open fun [forEach](index.md#1532301601%2FFunctions%2F-1216412040)(p0: [Consumer](https://docs.oracle.com/javase/8/docs/api/java/util/function/Consumer.html)<in [T](index.md)>) |
| [isEmpty](../-always-sorted/is-empty.md) | [jvm]<br>open override fun [isEmpty](../-always-sorted/is-empty.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [iterator](../-always-sorted/iterator.md) | [jvm]<br>open operator override fun [iterator](../-always-sorted/iterator.md)(): [MutableIterator](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-iterator/index.html)<[T](index.md)> |
| [parallelStream](../-worst-n-neuron-i-ds/index.md#-1592339412%2FFunctions%2F-1216412040) | [jvm]<br>open fun [parallelStream](../-worst-n-neuron-i-ds/index.md#-1592339412%2FFunctions%2F-1216412040)(): [Stream](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html)<[T](index.md)> |
| [pollFirst](../-always-sorted/poll-first.md) | [jvm]<br>fun [pollFirst](../-always-sorted/poll-first.md)() |
| [remove](../-always-sorted/remove.md) | [jvm]<br>open override fun [remove](../-always-sorted/remove.md)(element: [T](index.md)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [removeAll](../-always-sorted/remove-all.md) | [jvm]<br>open override fun [removeAll](../-always-sorted/remove-all.md)(elements: [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html)<[T](index.md)>): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [removeIf](index.md#1655623621%2FFunctions%2F-1216412040) | [jvm]<br>open fun [removeIf](index.md#1655623621%2FFunctions%2F-1216412040)(p0: [Predicate](https://docs.oracle.com/javase/8/docs/api/java/util/function/Predicate.html)<in [T](index.md)>): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [retainAll](../-always-sorted/retain-all.md) | [jvm]<br>open override fun [retainAll](../-always-sorted/retain-all.md)(elements: [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html)<[T](index.md)>): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [spliterator](../-worst-n-neuron-i-ds/index.md#1956926474%2FFunctions%2F-1216412040) | [jvm]<br>open override fun [spliterator](../-worst-n-neuron-i-ds/index.md#1956926474%2FFunctions%2F-1216412040)(): [Spliterator](https://docs.oracle.com/javase/8/docs/api/java/util/Spliterator.html)<[T](index.md)> |
| [stream](../-worst-n-neuron-i-ds/index.md#135225651%2FFunctions%2F-1216412040) | [jvm]<br>open fun [stream](../-worst-n-neuron-i-ds/index.md#135225651%2FFunctions%2F-1216412040)(): [Stream](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html)<[T](index.md)> |
| [toArray](../-worst-n-neuron-i-ds/index.md#-1215154575%2FFunctions%2F-1216412040) | [jvm]<br>~~open~~ ~~fun~~ ~~<~~[T](../-worst-n-neuron-i-ds/index.md#-1215154575%2FFunctions%2F-1216412040) : [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)~~>~~ [~~toArray~~](../-worst-n-neuron-i-ds/index.md#-1215154575%2FFunctions%2F-1216412040)~~(~~~~p0~~~~:~~ [IntFunction](https://docs.oracle.com/javase/8/docs/api/java/util/function/IntFunction.html)<[Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)<[T](../-worst-n-neuron-i-ds/index.md#-1215154575%2FFunctions%2F-1216412040)>>~~)~~~~:~~ [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)<[T](../-worst-n-neuron-i-ds/index.md#-1215154575%2FFunctions%2F-1216412040)> |

## Properties

| Name | Summary |
|---|---|
| [size](index.md#-1272685919%2FProperties%2F-1216412040) | [jvm]<br>open override val [size](index.md#-1272685919%2FProperties%2F-1216412040): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |

## Inheritors

| Name |
|---|
| [WorstNNeuronIDs](../-worst-n-neuron-i-ds/index.md) |
