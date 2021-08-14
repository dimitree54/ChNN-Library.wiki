//[chnn-library](../../../index.md)/[we.rashchenko.networks](../index.md)/[NeuralNetworkWithInput](index.md)

# NeuralNetworkWithInput

[jvm]\
interface [NeuralNetworkWithInput](index.md) : [NeuralNetwork](../-neural-network/index.md)

## Functions

| Name | Summary |
|---|---|
| [add](../-neural-network/add.md) | [jvm]<br>abstract fun [add](../-neural-network/add.md)(neuron: [Neuron](../../we.rashchenko.neurons/-neuron/index.md)): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [addConnection](../-neural-network/add-connection.md) | [jvm]<br>abstract fun [addConnection](../-neural-network/add-connection.md)(fromNeuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), toNeuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [addInputNeuron](add-input-neuron.md) | [jvm]<br>abstract fun [addInputNeuron](add-input-neuron.md)(neuron: [InputNeuron](../../we.rashchenko.neurons/-input-neuron/index.md)): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [getFeedback](../-neural-network/get-feedback.md) | [jvm]<br>abstract fun [getFeedback](../-neural-network/get-feedback.md)(neuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Feedback](../../we.rashchenko.utils/-feedback/index.md)? |
| [getNeuron](../-neural-network/get-neuron.md) | [jvm]<br>abstract fun [getNeuron](../-neural-network/get-neuron.md)(neuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Neuron](../../we.rashchenko.neurons/-neuron/index.md)? |
| [remove](../-neural-network/remove.md) | [jvm]<br>abstract fun [remove](../-neural-network/remove.md)(neuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [tick](../../we.rashchenko.base/-ticking/tick.md) | [jvm]<br>abstract fun [tick](../../we.rashchenko.base/-ticking/tick.md)() |

## Properties

| Name | Summary |
|---|---|
| [connections](index.md#-1660954864%2FProperties%2F-1216412040) | [jvm]<br>abstract val [connections](index.md#-1660954864%2FProperties%2F-1216412040): [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)<[Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html)<[Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)>> |
| [inputNeuronIDs](input-neuron-i-ds.md) | [jvm]<br>abstract val [inputNeuronIDs](input-neuron-i-ds.md): [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html)<[Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)> |
| [neuronIDs](index.md#-1204131328%2FProperties%2F-1216412040) | [jvm]<br>abstract val [neuronIDs](index.md#-1204131328%2FProperties%2F-1216412040): [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html)<[Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)> |
| [timeStep](index.md#1596239004%2FProperties%2F-1216412040) | [jvm]<br>abstract val [timeStep](index.md#1596239004%2FProperties%2F-1216412040): [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) |

## Inheritors

| Name |
|---|
| [ControlledNeuralNetwork](../-controlled-neural-network/index.md) |
| [StochasticNeuralNetwork](../-stochastic-neural-network/index.md) |
