//[chnn-library](../../../index.md)/[we.rashchenko.utils](../index.md)/[KNearestVectorsConnectionSampler](index.md)

# KNearestVectorsConnectionSampler

[jvm]\
class [KNearestVectorsConnectionSampler](index.md)(**k**: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html))

## Functions

| Name | Summary |
|---|---|
| [connectAll](connect-all.md) | [jvm]<br>fun [connectAll](connect-all.md)(allPositions: [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html)<[Vector2](../-vector2/index.md)>): [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)<[Vector2](../-vector2/index.md), [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html)<[Vector2](../-vector2/index.md)>> |
| [connectNew](connect-new.md) | [jvm]<br>fun [connectNew](connect-new.md)(newPosition: [Vector2](../-vector2/index.md), allPositions: [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html)<[Vector2](../-vector2/index.md)>): [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)<[Vector2](../-vector2/index.md), [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html)<[Vector2](../-vector2/index.md)>><br>As we can not rewire existing connections from connections sampler, calling connectNew breaks kNearestStructure. |
