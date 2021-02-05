In this task, you will be implementing the ”Recurrent Residual Convolutional Neural Network-based on U-Net (R2U-Net) for Medical Image Segmentation” paper and test it on cityscapes
dataset. This paper discusses an approach for image segmentation with three key benefits.
First, a residual unit helps when training deep architecture. Second, feature accumulation with
recurrent residual convolutional layers ensures better feature representation for segmentation
tasks. Third, it allows us to design better U-Net architecture with the same number of network
parameters with better performance for medical image segmentation.

## To Do
- [ ] Read the paper in detail and understand the architecture in depth.
- [ ] Implement the exact model presented in the paper. You have the freedom to play with
the dimensions and other hyper-parameters but the model should look exactly in terms
of the number of filters, layers, etc.
- [ ] Your implementation should provide a dedicated script for each part of the pipeline,i.e.
separate script for data loading, the model, training, testing, etc. We require you to have
a well-documented code written in a modular fashion. Do not copy-paste fancy codes
from the internet without knowing what they are doing. The way how you write the code
will affect the grade for this part.
- [ ] To use the cityscapes dataset you can either use the inbuilt data loader from Pytorch(part
of the torchvision package) or you can write your own data loader.
- [ ] In the paper there is a specific section which deals with the metrics involved namely the
”Quantitative Analysis Approaches” section. You are expected to show the results for
each of the metrics mentioned there (roughly 5 different metrics) in your experiments.
As a general guideline please try to have at first a functioning pipeline then try to tune
the parameters. We are interested more in the way how you approached the problem so try to
elaborate on the details.
