//[chnn-library](../../../index.md)/[we.rashchenko.neurons](../index.md)/[Neuron](index.md)

# Neuron

[jvm]\
interface [Neuron](index.md) : [Activity](../../we.rashchenko.base/-activity/index.md)

## Functions

| Name | Summary |
|---|---|
| [forgetSource](forget-source.md) | [jvm]<br>abstract fun [forgetSource](forget-source.md)(sourceId: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html))<br>External controller have decided to break connection between this neuron and other neuron with sourceId. |
| [getFeedback](get-feedback.md) | [jvm]<br>abstract fun [getFeedback](get-feedback.md)(sourceId: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Feedback](../../we.rashchenko.utils/-feedback/index.md)<br>External controller asks neuron's opinion about other neuron with sourceId. |
| [touch](touch.md) | [jvm]<br>abstract fun [touch](touch.md)(sourceId: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), timeStep: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)<br>If that called it means the neuron received incoming signal from other neuron with sourceId. |
| [update](update.md) | [jvm]<br>abstract fun [update](update.md)(feedback: [Feedback](../../we.rashchenko.utils/-feedback/index.md), timeStep: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html))<br>Called by external controller. |

## Properties

| Name | Summary |
|---|---|
| [active](index.md#1908443362%2FProperties%2F-1216412040) | [jvm]<br>abstract val [active](index.md#1908443362%2FProperties%2F-1216412040): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |

## Inheritors

| Name |
|---|
| [ControlledNeuron](../-controlled-neuron/index.md) |
| [InputNeuron](../-input-neuron/index.md) |
