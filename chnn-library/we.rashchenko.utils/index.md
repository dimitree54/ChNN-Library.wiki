//[chnn-library](../../index.md)/[we.rashchenko.utils](index.md)

# Package we.rashchenko.utils

## Types

| Name | Summary |
|---|---|
| [AlwaysSorted](-always-sorted/index.md) | [jvm]<br>open class [AlwaysSorted](-always-sorted/index.md)<[T](-always-sorted/index.md)>(**comparator**: [Comparator](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html)<[T](-always-sorted/index.md)>) : [MutableCollection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-collection/index.html)<[T](-always-sorted/index.md)> |
| [BestN](-best-n/index.md) | [jvm]<br>open class [BestN](-best-n/index.md)<[T](-best-n/index.md)>(**n**: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), **comparator**: [Comparator](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html)<[T](-best-n/index.md)>) : [AlwaysSorted](-always-sorted/index.md)<[T](-best-n/index.md)> <br>AlwaysSorted Collection with limited capacity. |
| [ExponentialMovingAverage](-exponential-moving-average/index.md) | [jvm]<br>class [ExponentialMovingAverage](-exponential-moving-average/index.md)(**initialValue**: [Double](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html), **eps**: [Double](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)) |
| [Feedback](-feedback/index.md) | [jvm]<br>data class [Feedback](-feedback/index.md)(**value**: [Double](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)) : [Comparable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-comparable/index.html)<[Feedback](-feedback/index.md)> <br>Wrapper for double feedback to make sure it meets limitations. |
| [InvertedNeuronsWithFeedbackComparator](-inverted-neurons-with-feedback-comparator/index.md) | [jvm]<br>class [InvertedNeuronsWithFeedbackComparator](-inverted-neurons-with-feedback-comparator/index.md) : [Comparator](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html)<[Pair](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-pair/index.html)<[Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), [Feedback](-feedback/index.md)>> |
| [KNearestVectorsConnectionSampler](-k-nearest-vectors-connection-sampler/index.md) | [jvm]<br>class [KNearestVectorsConnectionSampler](-k-nearest-vectors-connection-sampler/index.md)(**k**: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)) |
| [NeuronsWithFeedbackComparator](-neurons-with-feedback-comparator/index.md) | [jvm]<br>class [NeuronsWithFeedbackComparator](-neurons-with-feedback-comparator/index.md) : [Comparator](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html)<[Pair](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-pair/index.html)<[Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), [Feedback](-feedback/index.md)>> |
| [RandomPositionSampler](-random-position-sampler/index.md) | [jvm]<br>class [RandomPositionSampler](-random-position-sampler/index.md) : [Iterator](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-iterator/index.html)<[Vector2](-vector2/index.md)> <br>Samples Vector2 positions with x and y in 0..1 range Rectangular sampler samples positions with different probabilities for x and y. |
| [Vector2](-vector2/index.md) | [jvm]<br>data class [Vector2](-vector2/index.md)(**x**: [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html), **y**: [Float](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)) |
| [WorstNNeuronIDs](-worst-n-neuron-i-ds/index.md) | [jvm]<br>class [WorstNNeuronIDs](-worst-n-neuron-i-ds/index.md)(**n**: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)) : [BestN](-best-n/index.md)<[Pair](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-pair/index.html)<[Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), [Feedback](-feedback/index.md)>> |

## Functions

| Name | Summary |
|---|---|
| [clip](clip.md) | [jvm]<br>fun [Double](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html).[clip](clip.md)(minValue: [Double](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html) = 0.0, maxValue: [Double](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html) = 1.0): [Double](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html) |
| [getFeedback](get-feedback.md) | [jvm]<br>fun [ExponentialMovingAverage](-exponential-moving-average/index.md).[getFeedback](get-feedback.md)(): [Feedback](-feedback/index.md) |
| [softmax](softmax.md) | [jvm]<br>fun [softmax](softmax.md)(values: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)<[Double](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)>): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)<[Double](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)> |
| [update](update.md) | [jvm]<br>fun [ExponentialMovingAverage](-exponential-moving-average/index.md).[update](update.md)(feedback: [Feedback](-feedback/index.md)) |

## Properties

| Name | Summary |
|---|---|
| [randomIds](random-ids.md) | [jvm]<br>val [randomIds](random-ids.md): [Iterator](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-iterator/index.html)<[Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)> |
