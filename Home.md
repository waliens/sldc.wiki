# SLDC workflow

SLDC stands for **S**egment **L**ocate **D**ispatch **C**lassify. This framework aims at facilitating the development of algorithms for detecting objects in multi-gigapixel images. Particularly, it provides algorithm developers with a structure to define problem-dependent components of their processing  workflow (i.e. segmentation and classification) in a concise way. Every other concerns such as parallelization and large image handling are encapsulated by the framework. It also features a powerful and customizable logging system and some components to apply several workflows one after another on a same image.

***
# Algorithm

Given an image _I_ of dimensions _W_ x _H_ x _C_ where _W_ is the image width, _H_, the image height and _C_, the number of channels (e.g. 3 for RGB images, 4 for RGB images with an alpha channel), the algorithm steps are the following : 

1. [[Segment|segment]]
2. [[Locate|locate]]
3. [[Dispatch|dispatch]]
4. [[Classify|classify]]
!<img src="https://github.com/waliens/masterthesis/raw/master/image/workflow_illustration.png" width="300" alt="Workflow illustration">




## Segment 

**Input**: the image _I_ of dimensions _W x H x C_

**Output**: a binary mask _B_ of dimensions _W x H x 1_ locating the objects of interest in the image 

# Implementation

# Toy example


# Contributors

The workflow was first imagined by Jean-Michel Begon ([jm-begon](https://github.com/jm-begon)).
