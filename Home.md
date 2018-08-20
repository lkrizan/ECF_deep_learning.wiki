# Quick instructions for configuring models, evaluating models and creating extensions #

### Configuring the model 
- model architecture, loss function and weight initialization are configured in a separate file. Configuration file should be referenced in the ECF parameterization file:

```
#!xml
<Registry>
	<Entry key="configFilePath">./config.txt</Entry>

```
- configuration file consists out of four blocks: *Dataset*, *Layers*, *Loss* and *Initializer*

#### [Dataset] block 
- *Dataset* block is used for defining dataset reader, input and output shapes, batch size and weight decay (used in L2 regularization). In examples below shows *Dataset* block used for configuring CIFAR-10, MNIST, regression and PUF-attack models (regression and PUF-attacks are available in example_datasets directory). There are two dataset readers used for reading datasets out of text files: *NumericDatasetLoader* (everything is in the same file) and *IONumericDatasetLoader* (inputs and labels are in separate files). For usage, see example_dataset directory.

```
#!ini

# !!!CIFAR10 config!!!
[Dataset]
loader CIFAR10DatasetLoader
InputShape 32 32 3
OutputShape 10
inputFiles ../CIFAR10/data_batch_1.bin ../CIFAR10/data_batch_2.bin ../CIFAR10/data_batch_3.bin ../CIFAR10/data_batch_4.bin ../CIFAR10/data_batch_5.bin
batchSize 50
weightDecay 1e-3
```


```
#!ini
# !!!MNIST config!!!
[Dataset]
loader MNISTDatasetLoader
InputShape 28 28 1
OutputShape 10
inputFiles ../MNIST/train-images.idx3-ubyte
labelFiles ../MNIST/train-labels.idx1-ubyte
batchSize 100
weightDecay 0

```

```
#!ini
# !!!regression config!!!
[Dataset]
loader NumericDatasetLoader
InputShape 2
OutputShape 1
inputFiles ../example_datasets/regression_f5/train_dataset_f5.txt
batchSize 4000
weightDecay 1e-5
```


```
#!ini
# !!!PUF config!!!
[Dataset]
loader IONumericDatasetLoader
InputShape 64
OutputShape 1
inputFiles ../example_datasets/PUF/f_1x64_8192.txt
labelFiles ../example_datasets/PUF/r_1x64_8192.txt
batchSize 1024
weightDecay 0
```

#### [Layers] block 

- available options for layers with syntax:

```
#!xml

PaddedConv2D kernel_size,num_kernels stride  (uses TensorFlow 'SAME' padding option)
Conv2D kernel_size,num_kernels stride     (uses TensorFLow 'VALID' padding option)
PaddedMaxPool pool_size stride            (uses TensorFlow 'SAME' padding option, NOTE: does not work on no-gpu build)
Flatten   (no parameters, used for flattening 3D inputs into vectors)
FullyConnectedLayer num_neurons
```

- available activation functions:

```
#!xml

ReLUActivation
SigmoidActivation
TanhActivation
```
- during the initialization, all parameter shapes are checked and exception will be raised if shapes between layers are incompatible
- your final *Layers* block could look something like example shown below. It uses two convolution layers with kernel shape 5 x 5. The first one uses 16 filters and the second one uses 32 filters. Both use stride 1. Max pool is used with pool shape 2 x 2 with stride 2. The rest should be self-explanatory.

```
#!ini
[Layers]
PaddedConv2D 5,16 1
PaddedMaxPool 2 2
ReLUActivation
PaddedConv2D 5,32 1
PaddedMaxPool 2 2
ReLUActivation
Flatten
FullyConnectedLayer 120
ReLUActivation
FullyConnectedLayer 10

```

#### [Loss] block 
- this block defines which loss function is used. Available options are:

```
#!xml

SoftmaxCrossEntropyLossFunction
MeanSquaredLossFunction

```
- the block should include only one loss function

#### [Initializer] block
- this block defines which distribution is used for weights initialization. Available options are:

```
#!xml

TruncatedNormalDistributionRNG mean std_dev
NormalDistributionRNG mean std_dev
UniformDistributionRNG lbound ubound
```

- in total, your whole configuration file should look similar to this. Copy and paste it and change what you need.

```
#!ini

[Dataset]
loader IONumericDatasetLoader
InputShape 64
OutputShape 1
inputFiles ../example_datasets/PUF/f_1x64_8192.txt
labelFiles ../example_datasets/PUF/r_1x64_8192.txt
batchSize 1024
weightDecay 0

[Layers]
FullyConnectedLayer 15
ReLUActivation
FullyConnectedLayer 10
ReLUActivation
FullyConnectedLayer 1
TanhActivation

[Loss]
MeanSquaredLossFunction

[Initializer]
TruncatedNormalDistributionRNG 0 0.1
```

### Saving the model 
- saving is configured through ECF parameterization file. If enabled, model will always be saved in the terminating generation. If path configured does not exist, model will be saved to its './' directory. Model can also be saved periodically.

```
#!xml

<Registry>
	<Entry key="configFilePath">./config.txt</Entry> <!-- path to configuration file -->
	<Entry key="saveModel">1</Entry> <!-- enable saving -->
	<Entry key="saveModelMilestone">7500</Entry> <!-- periodical saving. leave as 0 or greater than term.maxgen if you don't want to use it. -->
	<Entry key="modelSavePath">../demo/PUF/</Entry> <!-- path to target directory for saving. it will not be created if it does not exist. -->
```

### Configuring Backpropagation algorithm parameters 
- Backpropagation algorithm can be used with decaying learning rate. It is defined with arguments *initialLearningRate*, *finalLearningRate* and *numSteps*. Learning rate will linearly decay from initial value to the final value through the defined number of steps.
- Backpropagation uses its own weight decay
- you can choose between standard gradient descent optimizer (*GradientDescentOptimizer* option) and Adam optimizer (*AdamOptimizer* option, recommended) for weight correction
- your ECF parameterization could look something like this:

```
#!xml

<Algorithm>
    <Backpropagation>
	    <Entry key="initialLearningRate">1e-4</Entry>
	    <Entry key="finalLearningRate">1e-3</Entry>
	    <Entry key="numSteps">1</Entry>
	    <Entry key="weightDecay">1e-3</Entry>
	    <Entry key="optimizer">AdamOptimizer</Entry>
    </Backpropagation>
</Algorithm>
```

- also, Backpropagation can be used combined with other ECF algorithms. After the correction with Backpropagation algorithm, you can run a number of generations of the other algorithm using the same population. You need to edit ECF State.cpp file to enable parameterization of multiple algorithms (see readme).

```
#!xml

<Algorithm>
    <Backpropagation>
	    <Entry key="initialLearningRate">1e-4</Entry>
	    <Entry key="finalLearningRate">1e-3</Entry>
	    <Entry key="numSteps">1</Entry>
	    <Entry key="weightDecay">1e-3</Entry>
	    <Entry key="optimizer">AdamOptimizer</Entry>
        <Entry key="nestedAlgorithmGenerations">1</Entry>
        <Entry key="nestedAlgorithm">EvolutionStrategy</Entry>
    </Backpropagation>

    <EvolutionStrategy>
	    <Entry key="lambda">15</Entry>
	    <Entry key="mu">15</Entry>
	    <Entry key="rho">1</Entry>
    </EvolutionStrategy>
</Algorithm>
```


### Testing the model

- saved (exported) model cannot be tested inside of this framework, but it is rather simple to do it through Python. Follow the installation instructions for TensorFlow for Python on TensorFlow website, and then see scripts included in the demo folder.
- model learning and testing can be performed automatically, see scripts included in testing folder








## Extending the framework

#### Adding new layers
- add new layers definitions to NetworkConfiguration namespace
- to add a new activation function, inherit from NonParameterizedLayer class
- to add a new layer which should be trained, inherit from ParameterizedLayer class
- layers should use TensorFlow operations in constructor to create output and in backward* methods for gradient calculation
- do not forget to register your layer classes in LayerFactory. Name used for registration is used while building the model from the parameterization.

#### Adding new dataset readers 
- add your classes to DatasetLoader namespace
- inherit from DatasetLoader<T1, T2> class
- T1 argument defines the primitive type used internally for storing inputs and T2 is used for storing outputs. You can use unsigned chars if you really want to save memory with no problem. All types will be automatically converted to float when input tensors are assigned. 
- read the file in your constructor (this anti-pattern is used a lot through the project), set input and label (output shapes) by assigning members m_LeariningExampleShape and m_LabelShape using NetworkConfiguration::Shape class and add all the learning examples through addLearningExample and addLabel methods (they take both pointers and iterators as arguments)
- once again, do not forget to register your reader in factory so it can be used in parameterization