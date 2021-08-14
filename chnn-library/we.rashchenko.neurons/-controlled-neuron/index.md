//[chnn-library](../../../index.md)/[we.rashchenko.neurons](../index.md)/[ControlledNeuron](index.md)

# ControlledNeuron

[jvm]\
class [ControlledNeuron](index.md)(**baseNeuron**: [Neuron](../-neuron/index.md), **creationTimeStep**: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)) : [Neuron](../-neuron/index.md)

## Functions

| Name | Summary |
|---|---|
| [forgetSource](forget-source.md) | [jvm]<br>open override fun [forgetSource](forget-source.md)(sourceId: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html))<br>External controller have decided to break connection between this neuron and other neuron with sourceId. |
| [getAverageActivity](get-average-activity.md) | [jvm]<br>fun [getAverageActivity](get-average-activity.md)(timeStep: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)): [Double](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html) |
| [getAverageTime](get-average-time.md) | [jvm]<br>fun [getAverageTime](get-average-time.md)(): [Double](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html) |
| [getFeedback](get-feedback.md) | [jvm]<br>open override fun [getFeedback](get-feedback.md)(sourceId: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)): [Feedback](../../we.rashchenko.utils/-feedback/index.md)<br>External controller asks neuron's opinion about other neuron with sourceId. |
| [touch](touch.md) | [jvm]<br>open override fun [touch](touch.md)(sourceId: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), timeStep: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)<br>If that called it means the neuron received incoming signal from other neuron with sourceId. |
| [update](update.md) | [jvm]<br>open override fun [update](update.md)(feedback: [Feedback](../../we.rashchenko.utils/-feedback/index.md), timeStep: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html))<br>Called by external controller. |

## Properties

| Name | Summary |
|---|---|
| [active](active.md) | [jvm]<br>open override val [active](active.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [control](control.md) | [jvm]<br>var [control](control.md): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) = false |
