//[chnn-library](../../../index.md)/[we.rashchenko.networks](../index.md)/[ControlledNeuralNetwork](index.md)

# ControlledNeuralNetwork

[jvm]\
class [ControlledNeuralNetwork](index.md)(**baseNeuralNetwork**: [NeuralNetworkWithInput](../-neural-network-with-input/index.md), **controller**: [NeuralNetworkController](../../we.rashchenko.networks.controllers/-neural-network-controller/index.md), **auditProbability**: [Double](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html), **updateControllerFeedbackPeriod**: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html), **controllerFeedbackWeight**: [Double](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)) : [NeuralNetworkWithInput](../-neural-network-with-input/index.md)

## Functions

| Name | Summary |
|---|---|
| [add](add.md) | [jvm]<br>open override fun [add](add.md)(neuron: [Neuron](../../we.rashchenko.neurons/-neuron/index.md)): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [addConnection](../-neural-network/add-connection.md) | [jvm]<br>open override fun [addConnection](../-neural-network/add-connection.md)(fromNeuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), toNeuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [addInputNeuron](add-input-neuron.md) | [jvm]<br>open override fun [addInputNeuron](add-input-neuron.md)(neuron: [InputNeuron](../../we.rashchenko.neurons/-input-neuron/index.md)): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [getCollaborativeFeedback](get-collaborative-feedback.md) | [jvm]<br>fun [getCollaborativeFeedback](get-collaborative-feedback.md)(neuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Feedback](../../we.rashchenko.utils/-feedback/index.md)? |
| [getControllerFeedback](get-controller-feedback.md) | [jvm]<br>fun [getControllerFeedback](get-controller-feedback.md)(neuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Feedback](../../we.rashchenko.utils/-feedback/index.md)? |
| [getFeedback](get-feedback.md) | [jvm]<br>open override fun [getFeedback](get-feedback.md)(neuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Feedback](../../we.rashchenko.utils/-feedback/index.md)? |
| [getNeuron](../-neural-network/get-neuron.md) | [jvm]<br>open override fun [getNeuron](../-neural-network/get-neuron.md)(neuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Neuron](../../we.rashchenko.neurons/-neuron/index.md)? |
| [remove](remove.md) | [jvm]<br>open override fun [remove](remove.md)(neuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [tick](tick.md) | [jvm]<br>open override fun [tick](tick.md)() |

## Properties

| Name | Summary |
|---|---|
| [connections](index.md#1395267432%2FProperties%2F-1216412040) | [jvm]<br>open override val [connections](index.md#1395267432%2FProperties%2F-1216412040): [Map](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)<[Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html)<[Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)>> |
| [inputNeuronIDs](index.md#636092162%2FProperties%2F-1216412040) | [jvm]<br>open override val [inputNeuronIDs](index.md#636092162%2FProperties%2F-1216412040): [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html)<[Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)> |
| [neuronIDs](index.md#-1339498408%2FProperties%2F-1216412040) | [jvm]<br>open override val [neuronIDs](index.md#-1339498408%2FProperties%2F-1216412040): [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html)<[Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)> |
| [timeStep](index.md#1591872324%2FProperties%2F-1216412040) | [jvm]<br>open override val [timeStep](index.md#1591872324%2FProperties%2F-1216412040): [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) |
