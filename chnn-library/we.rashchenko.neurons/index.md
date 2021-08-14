//[chnn-library](../../index.md)/[we.rashchenko.neurons](index.md)

# Package we.rashchenko.neurons

## Types

| Name | Summary |
|---|---|
| [ControlledNeuron](-controlled-neuron/index.md) | [jvm]<br>class [ControlledNeuron](-controlled-neuron/index.md)(**baseNeuron**: [Neuron](-neuron/index.md), **creationTimeStep**: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)) : [Neuron](-neuron/index.md) |
| [InputNeuron](-input-neuron/index.md) | [jvm]<br>interface [InputNeuron](-input-neuron/index.md) : [Neuron](-neuron/index.md) |
| [MirroringNeuron](-mirroring-neuron/index.md) | [jvm]<br>class [MirroringNeuron](-mirroring-neuron/index.md)(**externalActivity**: [Activity](../we.rashchenko.base/-activity/index.md), **baseNeuron**: [Neuron](-neuron/index.md)) : [InputNeuron](-input-neuron/index.md) |
| [Neuron](-neuron/index.md) | [jvm]<br>interface [Neuron](-neuron/index.md) : [Activity](../we.rashchenko.base/-activity/index.md) |
| [NeuronsManager](-neurons-manager/index.md) | [jvm]<br>class [NeuronsManager](-neurons-manager/index.md) : [NeuronsSampler](-neurons-sampler/index.md) |
| [NeuronsSampler](-neurons-sampler/index.md) | [jvm]<br>interface [NeuronsSampler](-neurons-sampler/index.md) |
