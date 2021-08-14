//[chnn-library](../../../index.md)/[we.rashchenko.networks](../index.md)/[StochasticNeuralNetwork](index.md)

# StochasticNeuralNetwork

[jvm]\
class [StochasticNeuralNetwork](index.md) : [NeuralNetworkWithInput](../-neural-network-with-input/index.md)

## Functions

| Name | Summary |
|---|---|
| [add](add.md) | [jvm]<br>open override fun [add](add.md)(neuron: [Neuron](../../we.rashchenko.neurons/-neuron/index.md)): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [addConnection](add-connection.md) | [jvm]<br>open override fun [addConnection](add-connection.md)(fromNeuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), toNeuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [addInputNeuron](add-input-neuron.md) | [jvm]<br>open override fun [addInputNeuron](add-input-neuron.md)(neuron: [InputNeuron](../../we.rashchenko.neurons/-input-neuron/index.md)): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [getFeedback](get-feedback.md) | [jvm]<br>open override fun [getFeedback](get-feedback.md)(neuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Feedback](../../we.rashchenko.utils/-feedback/index.md)? |
| [getNeuron](get-neuron.md) | [jvm]<br>open override fun [getNeuron](get-neuron.md)(neuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Neuron](../../we.rashchenko.neurons/-neuron/index.md)? |
| [remove](remove.md) | [jvm]<br>open override fun [remove](remove.md)(neuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [tick](tick.md) | [jvm]<br>open override fun [tick](tick.md)() |

## Properties

| Name | Summary |
|---|---|
| [connections](connections.md) | [jvm]<br>open override val [connections](connections.md): [MutableMap](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-map/index.html)<[Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), [MutableList](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-list/index.html)<[Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)>> |
| [inputNeuronIDs](input-neuron-i-ds.md) | [jvm]<br>open override val [inputNeuronIDs](input-neuron-i-ds.md): [MutableSet](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-set/index.html)<[Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)> |
| [neuronIDs](neuron-i-ds.md) | [jvm]<br>open override val [neuronIDs](neuron-i-ds.md): [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html)<[Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)> |
| [timeStep](time-step.md) | [jvm]<br>open override var [timeStep](time-step.md): [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) = 0 |
