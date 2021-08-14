//[chnn-library](../../index.md)/[we.rashchenko.networks](index.md)

# Package we.rashchenko.networks

## Types

| Name | Summary |
|---|---|
| [ControlledNeuralNetwork](-controlled-neural-network/index.md) | [jvm]<br>class [ControlledNeuralNetwork](-controlled-neural-network/index.md)(**baseNeuralNetwork**: [NeuralNetworkWithInput](-neural-network-with-input/index.md), **controller**: [NeuralNetworkController](../we.rashchenko.networks.controllers/-neural-network-controller/index.md), **auditProbability**: [Double](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html), **updateControllerFeedbackPeriod**: [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html), **controllerFeedbackWeight**: [Double](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)) : [NeuralNetworkWithInput](-neural-network-with-input/index.md) |
| [Evolution](-evolution/index.md) | [jvm]<br>class [Evolution](-evolution/index.md)(**builder**: [NeuralNetworkBuilder](../we.rashchenko.networks.builders/-neural-network-builder/index.md), **neuronsForSelection**: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), **warningsBeforeKill**: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html), **stepProbability**: [Double](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)) |
| [NeuralNetwork](-neural-network/index.md) | [jvm]<br>interface [NeuralNetwork](-neural-network/index.md) : [Ticking](../we.rashchenko.base/-ticking/index.md) |
| [NeuralNetworkWithInput](-neural-network-with-input/index.md) | [jvm]<br>interface [NeuralNetworkWithInput](-neural-network-with-input/index.md) : [NeuralNetwork](-neural-network/index.md) |
| [StochasticNeuralNetwork](-stochastic-neural-network/index.md) | [jvm]<br>class [StochasticNeuralNetwork](-stochastic-neural-network/index.md) : [NeuralNetworkWithInput](-neural-network-with-input/index.md) |
