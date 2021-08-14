//[chnn-library](../../../index.md)/[we.rashchenko.utils](../index.md)/[KNearestVectorsConnectionSampler](index.md)/[connectNew](connect-new.md)

# connectNew

[jvm]\
fun [connectNew](connect-new.md)(newPosition: [Vector2](../-vector2/index.md), allPositions: [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html)<[Vector2](../-vector2/index.md)>): [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)<[Vector2](../-vector2/index.md), [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html)<[Vector2](../-vector2/index.md)>>

As we can not rewire existing connections from connections sampler, calling connectNew breaks kNearestStructure. That function connects newPosition to kNearest positions, but also connects each of those nearest positions to that new position, making them not kNearest.
