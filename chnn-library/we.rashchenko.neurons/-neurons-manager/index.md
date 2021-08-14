//[chnn-library](../../../index.md)/[we.rashchenko.neurons](../index.md)/[NeuronsManager](index.md)

# NeuronsManager

[jvm]\
class [NeuronsManager](index.md) : [NeuronsSampler](../-neurons-sampler/index.md)

## Functions

| Name | Summary |
|---|---|
| [add](add.md) | [jvm]<br>fun [add](add.md)(sampler: [NeuronsSampler](../-neurons-sampler/index.md)) |
| [getSummary](get-summary.md) | [jvm]<br>fun [getSummary](get-summary.md)(): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [next](next.md) | [jvm]<br>open override fun [next](next.md)(id: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Neuron](../-neuron/index.md) |
| [reportDeath](report-death.md) | [jvm]<br>open override fun [reportDeath](report-death.md)(id: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)) |
| [reportFeedback](report-feedback.md) | [jvm]<br>open override fun [reportFeedback](report-feedback.md)(id: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), feedback: [Feedback](../../we.rashchenko.utils/-feedback/index.md)) |

## Properties

| Name | Summary |
|---|---|
| [name](name.md) | [jvm]<br>open override val [name](name.md): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
