# SLDC framework

SLDC stands for **S**egment **L**ocate **D**ispatch **C**lassify. This framework aims at facilitating the development of algorithms for detecting objects in multi-gigapixel images. Particularly, it provides algorithm developers with a structure to define problem-dependent components of their processing  workflow (i.e. segmentation and classification) in a concise way. Every other concerns such as parallelization and large image handling are encapsulated by the framework. It also features a powerful and customizable logging system and some components to apply several workflows one after another on a same image.

# How it works ?
## Workflow 

Objects of interest are located in the input image and classified by a workflow illustrated in the following Figure.

<img alt="Workflow illustration" src="https://raw.githubusercontent.com/waliens/masterthesis/master/image/workflow_illustration.png" width="600">

The input image (top-left corner of the Figure) is first processed by a segmentation procedure **S** producing a segmentation mask which locates the objects of interest. Then, a **L** procedure extracts some polygons representing the objects of interest from the binary mask. The objects (i.e. polygons) are then dispatched to their most adequate classifier using the **D** procedure and then finally classified by the set of classifiers **T1**, **T2**,...
 
# Toy example


# Contributors

The idea behind the framework was first imagined by Jean-Michel Begon ([jm-begon](https://github.com/jm-begon)).
