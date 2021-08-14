//[chnn-library](../../../index.md)/[we.rashchenko.utils](../index.md)/[RandomPositionSampler](index.md)

# RandomPositionSampler

[jvm]\
class [RandomPositionSampler](index.md) : [Iterator](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-iterator/index.html)<[Vector2](../-vector2/index.md)> 

Samples Vector2 positions with x and y in 0..1 range Rectangular sampler samples positions with different probabilities for x and y. So if you need uniformly fill rectangular box with point use it, density for x and y will be equal in that box.

## Constructors

| | |
|---|---|
| [RandomPositionSampler](-random-position-sampler.md) | [jvm]<br>fun [RandomPositionSampler](-random-position-sampler.md)() |

## Functions

| Name | Summary |
|---|---|
| [forEachRemaining](index.md#1665497541%2FFunctions%2F-1216412040) | [jvm]<br>open fun [forEachRemaining](index.md#1665497541%2FFunctions%2F-1216412040)(p0: [Consumer](https://docs.oracle.com/javase/8/docs/api/java/util/function/Consumer.html)<in [Vector2](../-vector2/index.md)>) |
| [hasNext](has-next.md) | [jvm]<br>open operator override fun [hasNext](has-next.md)(): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [next](next.md) | [jvm]<br>open operator override fun [next](next.md)(): [Vector2](../-vector2/index.md) |
