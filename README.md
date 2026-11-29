# Project summary 
**This was an attempt to build a CNN to achieve 90%+ accuracy on the CIFAR10 dataset.**

The project concludes after having achieved ~82% training and testing accuracies because implementing the next viable solution would require a complete code overhaul for which there is little time at the moment. 

But the project was not futile because we learnt that:

* More layers ≠ better learning
* A large validation split is unnecessary
* Too much augmentation can work against the model's learning process
* It is important to determine whether residual blocks will be used before we start, given that you need Functional API for them

_We will aim to apply what we have learnt on a bigger, more clinically relevant dataset soon. Stay tuned._
