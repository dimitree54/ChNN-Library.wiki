//[chnn-library](../../../index.md)/[we.rashchenko.neurons](../index.md)/[InputNeuron](index.md)

# InputNeuron

[jvm]\
interface [InputNeuron](index.md) : [Neuron](../-neuron/index.md)

## Functions

| Name | Summary |
|---|---|
| [forgetSource](../-neuron/forget-source.md) | [jvm]<br>abstract fun [forgetSource](../-neuron/forget-source.md)(sourceId: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html))<br>External controller have decided to break connection between this neuron and other neuron with sourceId. |
| [getFeedback](../-neuron/get-feedback.md) | [jvm]<br>abstract fun [getFeedback](../-neuron/get-feedback.md)(sourceId: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Feedback](../../we.rashchenko.utils/-feedback/index.md)<br>External controller asks neuron's opinion about other neuron with sourceId. |
| [getInternalFeedback](get-internal-feedback.md) | [jvm]<br>abstract fun [getInternalFeedback](get-internal-feedback.md)(): [Feedback](../../we.rashchenko.utils/-feedback/index.md) |
| [touch](../-neuron/touch.md) | [jvm]<br>abstract fun [touch](../-neuron/touch.md)(sourceId: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), timeStep: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)<br>If that called it means the neuron received incoming signal from other neuron with sourceId. |
| [update](../-neuron/update.md) | [jvm]<br>abstract fun [update](../-neuron/update.md)(feedback: [Feedback](../../we.rashchenko.utils/-feedback/index.md), timeStep: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html))<br>Called by external controller. |

## Properties

| Name | Summary |
|---|---|
| [active](index.md#729403806%2FProperties%2F-1216412040) | [jvm]<br>abstract val [active](index.md#729403806%2FProperties%2F-1216412040): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |

## Inheritors

| Name |
|---|
| [MirroringNeuron](../-mirroring-neuron/index.md) |
