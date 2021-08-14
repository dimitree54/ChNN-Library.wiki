//[chnn-library](../../../index.md)/[we.rashchenko.neurons](../index.md)/[Neuron](index.md)/[touch](touch.md)

# touch

[jvm]\
abstract fun [touch](touch.md)(sourceId: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), timeStep: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)

If that called it means the neuron received incoming signal from other neuron with sourceId. The set of possible incoming sourceId is dynamic and may change with time. Here active property may be changed.
