//[chnn-library](../../../index.md)/[we.rashchenko.neurons](../index.md)/[ControlledNeuron](index.md)/[update](update.md)

# update

[jvm]\
open override fun [update](update.md)(feedback: [Feedback](../../we.rashchenko.utils/-feedback/index.md), timeStep: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html))

Called by external controller. Here you can change weights based on feedback. Usually it will be called when active==true, so active neuron can train itself. But if it called anf active==false it means that this neuron activates too rarely and become candidate for pruning. In that case you can try to do something (for example increase activation probability) to avoid that.
