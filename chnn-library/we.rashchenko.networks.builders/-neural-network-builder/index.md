//[chnn-library](../../../index.md)/[we.rashchenko.networks.builders](../index.md)/[NeuralNetworkBuilder](index.md)

# NeuralNetworkBuilder

[jvm]\
interface [NeuralNetworkBuilder](index.md)

## Functions

| Name | Summary |
|---|---|
| [addNeuron](add-neuron.md) | [jvm]<br>abstract fun [addNeuron](add-neuron.md)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [remove](remove.md) | [jvm]<br>abstract fun [remove](remove.md)(neuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [reportFeedback](report-feedback.md) | [jvm]<br>abstract fun [reportFeedback](report-feedback.md)(neuronID: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), feedback: [Feedback](../../we.rashchenko.utils/-feedback/index.md)) |

## Properties

| Name | Summary |
|---|---|
| [neuralNetwork](neural-network.md) | [jvm]<br>abstract val [neuralNetwork](neural-network.md): [NeuralNetwork](../../we.rashchenko.networks/-neural-network/index.md) |

## Inheritors

| Name |
|---|
| [NeuralNetworkIn2DBuilder](../-neural-network-in2-d-builder/index.md) |
