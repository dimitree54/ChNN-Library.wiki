//[chnn-library](../../../index.md)/[we.rashchenko.networks.builders](../index.md)/[NeuralNetworkIn2DBuilder](index.md)

# NeuralNetworkIn2DBuilder

[jvm]\
class [NeuralNetworkIn2DBuilder](index.md)(**neuralNetwork**: [NeuralNetworkWithInput](../../we.rashchenko.networks/-neural-network-with-input/index.md), **neuronsSampler**: [NeuronsSampler](../../we.rashchenko.neurons/-neurons-sampler/index.md)) : [NeuralNetworkBuilder](../-neural-network-builder/index.md)

## Functions

| Name | Summary |
|---|---|
| [addNeuron](add-neuron.md) | [jvm]<br>open override fun [addNeuron](add-neuron.md)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [getPosition](get-position.md) | [jvm]<br>fun [getPosition](get-position.md)(neuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Vector2](../../we.rashchenko.utils/-vector2/index.md)? |
| [initialise](initialise.md) | [jvm]<br>fun [initialise](initialise.md)(numberOfNeurons: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), environment: [Environment](../../we.rashchenko.environments/-environment/index.md)) |
| [remove](remove.md) | [jvm]<br>open override fun [remove](remove.md)(neuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [reportFeedback](report-feedback.md) | [jvm]<br>open override fun [reportFeedback](report-feedback.md)(neuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), feedback: [Feedback](../../we.rashchenko.utils/-feedback/index.md)) |

## Properties

| Name | Summary |
|---|---|
| [neuralNetwork](neural-network.md) | [jvm]<br>open override val [neuralNetwork](neural-network.md): [NeuralNetworkWithInput](../../we.rashchenko.networks/-neural-network-with-input/index.md) |
