//[chnn-library](../../../index.md)/[we.rashchenko.networks](../index.md)/[NeuralNetwork](index.md)

# NeuralNetwork

[jvm]\
interface [NeuralNetwork](index.md) : [Ticking](../../we.rashchenko.base/-ticking/index.md)

## Functions

| Name | Summary |
|---|---|
| [add](add.md) | [jvm]<br>abstract fun [add](add.md)(neuron: [Neuron](../../we.rashchenko.neurons/-neuron/index.md)): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [addConnection](add-connection.md) | [jvm]<br>abstract fun [addConnection](add-connection.md)(fromNeuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), toNeuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [getFeedback](get-feedback.md) | [jvm]<br>abstract fun [getFeedback](get-feedback.md)(neuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Feedback](../../we.rashchenko.utils/-feedback/index.md)? |
| [getNeuron](get-neuron.md) | [jvm]<br>abstract fun [getNeuron](get-neuron.md)(neuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Neuron](../../we.rashchenko.neurons/-neuron/index.md)? |
| [remove](remove.md) | [jvm]<br>abstract fun [remove](remove.md)(neuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [tick](../../we.rashchenko.base/-ticking/tick.md) | [jvm]<br>abstract fun [tick](../../we.rashchenko.base/-ticking/tick.md)() |

## Properties

| Name | Summary |
|---|---|
| [connections](connections.md) | [jvm]<br>abstract val [connections](connections.md): [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)<[Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html)<[Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)>> |
| [neuronIDs](neuron-i-ds.md) | [jvm]<br>abstract val [neuronIDs](neuron-i-ds.md): [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html)<[Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)> |
| [timeStep](index.md#83963442%2FProperties%2F-1216412040) | [jvm]<br>abstract val [timeStep](index.md#83963442%2FProperties%2F-1216412040): [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) |

## Inheritors

| Name |
|---|
| [NeuralNetworkWithInput](../-neural-network-with-input/index.md) |
