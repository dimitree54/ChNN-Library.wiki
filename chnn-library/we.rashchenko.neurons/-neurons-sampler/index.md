//[chnn-library](../../../index.md)/[we.rashchenko.neurons](../index.md)/[NeuronsSampler](index.md)

# NeuronsSampler

[jvm]\
interface [NeuronsSampler](index.md)

## Functions

| Name | Summary |
|---|---|
| [next](next.md) | [jvm]<br>abstract fun [next](next.md)(id: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Neuron](../-neuron/index.md) |
| [reportDeath](report-death.md) | [jvm]<br>abstract fun [reportDeath](report-death.md)(id: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)) |
| [reportFeedback](report-feedback.md) | [jvm]<br>abstract fun [reportFeedback](report-feedback.md)(id: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), feedback: [Feedback](../../we.rashchenko.utils/-feedback/index.md)) |

## Properties

| Name | Summary |
|---|---|
| [name](name.md) | [jvm]<br>abstract val [name](name.md): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |

## Inheritors

| Name |
|---|
| [NeuronsManager](../-neurons-manager/index.md) |
