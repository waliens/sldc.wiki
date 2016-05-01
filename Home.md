# SLDC workflow

SLDC stands for **S**egment **L**ocate **D**ispatch **C**lassify. This workflow aims at facilitating the development of algorithms for detecting objects in large images (typically more than 10 gigapixels). The idea was initially developed by Jean-Michel Begon ([jm-begon](https://github.com/jm-begon)) while he was implementing an algorithm of cell detection in thyroid punction slides. The algorithm presentation, some details about this implementation as well as a toy example are given below.

# Algorithm

Given an image _I_ of dimensions _W_ x _H_ x _C_ where _W_ is the image width, _H_, the image height and _C_, the number of channels (e.g. 3 for RGB images, 4 for RGB images with an alpha channel), the algorithm steps are the following : 

1. [[Segment|segment]]
2. [[Locate|locate]]
3. [[Dispatch|dispatch]]
4. [[Classify|classify]]

## Segment 

**Input**: the image _I_ of dimensions _W x H x C_

**Output**: a binary mask _B_ of dimensions _W x H x 1_ locating the objects of interest in the image 

# Implementation

# Toy example


 