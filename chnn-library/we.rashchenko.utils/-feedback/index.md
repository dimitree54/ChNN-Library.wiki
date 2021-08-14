//[chnn-library](../../../index.md)/[we.rashchenko.utils](../index.md)/[Feedback](index.md)

# Feedback

[jvm]\
data class [Feedback](index.md)(**value**: [Double](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)) : [Comparable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-comparable/index.html)<[Feedback](index.md)> 

Wrapper for double feedback to make sure it meets limitations. feedback 0 is positive, for high-quality neurons; feedback < 0 is negative, for neurons that does not help; feedback == 0 is neutral

## Constructors

| | |
|---|---|
| [Feedback](-feedback.md) | [jvm]<br>fun [Feedback](-feedback.md)(value: [Double](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)) |

## Types

| Name | Summary |
|---|---|
| [Companion](-companion/index.md) | [jvm]<br>object [Companion](-companion/index.md) |

## Functions

| Name | Summary |
|---|---|
| [compareTo](compare-to.md) | [jvm]<br>open operator override fun [compareTo](compare-to.md)(other: [Feedback](index.md)): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |

## Properties

| Name | Summary |
|---|---|
| [value](value.md) | [jvm]<br>val [value](value.md): [Double](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html) |
