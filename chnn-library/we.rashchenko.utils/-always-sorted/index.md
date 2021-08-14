//[chnn-library](../../../index.md)/[we.rashchenko.utils](../index.md)/[AlwaysSorted](index.md)

# AlwaysSorted

[jvm]\
open class [AlwaysSorted](index.md)<[T](index.md)>(**comparator**: [Comparator](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html)<[T](index.md)>) : [MutableCollection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-collection/index.html)<[T](index.md)>

## Functions

| Name | Summary |
|---|---|
| [add](add.md) | [jvm]<br>open override fun [add](add.md)(element: [T](index.md)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [addAll](add-all.md) | [jvm]<br>open override fun [addAll](add-all.md)(elements: [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html)<[T](index.md)>): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [clear](clear.md) | [jvm]<br>open override fun [clear](clear.md)() |
| [comparator](comparator.md) | [jvm]<br>fun [comparator](comparator.md)(): [Comparator](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html)<[T](index.md)> |
| [contains](contains.md) | [jvm]<br>open operator override fun [contains](contains.md)(element: [T](index.md)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [containsAll](contains-all.md) | [jvm]<br>open override fun [containsAll](contains-all.md)(elements: [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html)<[T](index.md)>): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [forEach](../-best-n/index.md#1532301601%2FFunctions%2F-1216412040) | [jvm]<br>open fun [forEach](../-best-n/index.md#1532301601%2FFunctions%2F-1216412040)(p0: [Consumer](https://docs.oracle.com/javase/8/docs/api/java/util/function/Consumer.html)<in [T](index.md)>) |
| [isEmpty](is-empty.md) | [jvm]<br>open override fun [isEmpty](is-empty.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [iterator](iterator.md) | [jvm]<br>open operator override fun [iterator](iterator.md)(): [MutableIterator](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-iterator/index.html)<[T](index.md)> |
| [parallelStream](../-worst-n-neuron-i-ds/index.md#-1592339412%2FFunctions%2F-1216412040) | [jvm]<br>open fun [parallelStream](../-worst-n-neuron-i-ds/index.md#-1592339412%2FFunctions%2F-1216412040)(): [Stream](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html)<[T](index.md)> |
| [pollFirst](poll-first.md) | [jvm]<br>fun [pollFirst](poll-first.md)() |
| [remove](remove.md) | [jvm]<br>open override fun [remove](remove.md)(element: [T](index.md)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [removeAll](remove-all.md) | [jvm]<br>open override fun [removeAll](remove-all.md)(elements: [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html)<[T](index.md)>): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [removeIf](../-best-n/index.md#1655623621%2FFunctions%2F-1216412040) | [jvm]<br>open fun [removeIf](../-best-n/index.md#1655623621%2FFunctions%2F-1216412040)(p0: [Predicate](https://docs.oracle.com/javase/8/docs/api/java/util/function/Predicate.html)<in [T](index.md)>): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [retainAll](retain-all.md) | [jvm]<br>open override fun [retainAll](retain-all.md)(elements: [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html)<[T](index.md)>): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [spliterator](../-worst-n-neuron-i-ds/index.md#1956926474%2FFunctions%2F-1216412040) | [jvm]<br>open override fun [spliterator](../-worst-n-neuron-i-ds/index.md#1956926474%2FFunctions%2F-1216412040)(): [Spliterator](https://docs.oracle.com/javase/8/docs/api/java/util/Spliterator.html)<[T](index.md)> |
| [stream](../-worst-n-neuron-i-ds/index.md#135225651%2FFunctions%2F-1216412040) | [jvm]<br>open fun [stream](../-worst-n-neuron-i-ds/index.md#135225651%2FFunctions%2F-1216412040)(): [Stream](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html)<[T](index.md)> |
| [toArray](../-worst-n-neuron-i-ds/index.md#-1215154575%2FFunctions%2F-1216412040) | [jvm]<br>~~open~~ ~~fun~~ ~~<~~[T](../-worst-n-neuron-i-ds/index.md#-1215154575%2FFunctions%2F-1216412040) : [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)~~>~~ [~~toArray~~](../-worst-n-neuron-i-ds/index.md#-1215154575%2FFunctions%2F-1216412040)~~(~~~~p0~~~~:~~ [IntFunction](https://docs.oracle.com/javase/8/docs/api/java/util/function/IntFunction.html)<[Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)<[T](../-worst-n-neuron-i-ds/index.md#-1215154575%2FFunctions%2F-1216412040)>>~~)~~~~:~~ [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)<[T](../-worst-n-neuron-i-ds/index.md#-1215154575%2FFunctions%2F-1216412040)> |

## Properties

| Name | Summary |
|---|---|
| [size](size.md) | [jvm]<br>open override val [size](size.md): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |

## Inheritors

| Name |
|---|
| [BestN](../-best-n/index.md) |
