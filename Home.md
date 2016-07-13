# SLDC framework

SLDC stands for **S**egment **L**ocate **D**ispatch **C**lassify. This framework aims at facilitating the development of algorithms for detecting objects in multi-gigapixel images. Particularly, it provides algorithm developers with a structure to define problem-dependent components of their processing  workflow (i.e. segmentation and classification) in a concise way. Every other concerns such as parallelization and large image handling are encapsulated by the framework. It also features a powerful and customizable logging system and some components to apply several workflows one after another on a same image.

# How it works ?
## Workflow 

Objects of interest are located in the input image and classified by a workflow illustrated in the following Figure.

<img alt="Workflow illustration" src="https://raw.githubusercontent.com/waliens/masterthesis/master/image/workflow_illustration.png" width="600">

The input image (top-left corner of the Figure) is first processed by a segmentation procedure **S** producing a segmentation mask which locates the objects of interest. Then, a **L** procedure extracts some polygons representing the objects of interest from the binary mask. The objects (i.e. polygons) are then dispatched to their most adequate classifier using the **D** procedure and then finally classified by the set of classifiers **T1**, **T2**,...
The dispatching procedure associates a binary predicate **p** to each classifier. An object is dispatched to the classifier **Ti** if its dispatching rule **pi** evaluates this object to true. 

The problem-dependent components that must be defined are the segmentation procedure **S**, the dispatching predicates **pi** and the classifiers **Ti**. 

## Chaining workflows

# Toy examples

This section presents two toy examples illustrating how to use the framework. 

When applying the framework, the first thing to do is to define the image representation. In this case, one can use a common representation for both examples. 

```python
import numpy as np
from sldc import Image

class NumpyImage(Image):
    def __init__(self, np_image):
        """An image represented as a numpy ndarray"""
        self._np_image = np_image

    @property
    def np_image(self):
        return self._np_image

    @property
    def channels(self):
        shape = self._np_image.shape
        return shape[2] if len(shape) == 3 else 1

    @property
    def width(self):
        return self._np_image.shape[1]

    @property
    def height(self):
        return self._np_image.shape[0]
```


## Simple workflow

The objective for this first example is to detect in the following image whether the objects are squares or circles and to detect their color.

<img src="https://raw.githubusercontent.com/waliens/masterthesis/master/image/toy_example.png" alt="First toy example's image" height="250"/>

### Defining the segmenter

```python
from sldc import Segmenter
class CustomSegmenter(Segmenter):
    """Every non black pixel are in object of interests"""
    def segment(self, image):
        return (image > 0).astype("uint8")
```

### Defining the dispatching rules

```python
from util import circularity
from sldc import DispatchingRule

class CircleRule(DispatchingRule):
    """A rule which matches circle polygons"""
    def evaluate_batch(self, image, polygons):
        return [circularity(p) > 0.85 for p in polygons]


class SquareRule(DispatchingRule):
    """A rule that matches square polygons"""
    def evaluate_batch(self, image, polygons):
        return [circularity(p) <= 0.85 for p in polygons]
```

### Defining the classifiers

```python
class CircleClassifier(PolygonClassifier):
    def predict_batch(self, image, polygons):
        """A polygon classifier which always predict 1 with a probablility 1.0"""
        return [1] * len(polygons), [1.0] * len(polygons)
```

### Workflow chaining 

```python
from sldc import PolygonClassifier

class ColorClassifier(PolygonClassifier):
    """A classifier which returns the color class of the center point of the polygon"""
    GREY = 0
    WHITE = 1

    def predict_batch(self, image, polygons):
        classes = []
        for polygon in polygons:
            window = image.window_from_polygon(polygon)
            sub_image = window.np_image
            pxl = sub_image[int(polygon.centroid.y) - window.offset_y][int(polygon.centroid.x) - window.offset_x]
            if pxl == 255:
                classes.append(ColorClassifier.WHITE)
            elif 0 < pxl < 255:
                classes.append(ColorClassifier.GREY)
            else:
                classes.append(None)
        return classes, [1.0] * len(polygons)
```

### Building and using the workflow object

```python
from sldc import WorkflowBuilder

# Build the workflow
builder = WorkflowBuilder()
builder.set_segmenter(CustomSegementer())
builder.add_classifier(CircleRule(), ColorClassifier(), dispatching_label="circle")
builder.add_classifier(SquareRule(), ColorClassifier(), dispatching_label="square")
workflow = builder.get()

# Execute
results = workflow.process(NumpyImage(image))

# Go through the detected objects
for polygon, dispatch, label, proba in results:
  print "Detected polygon {}".format(polygon)
  print "Dispatched by '{}'".format(dispatch)
  print "Predicted class {}".format(label)
  print "Probability {}".format(proba)
  print ""
```

Executed on the image shown in the introduction of this example, this script should produce the following output: 

```
Detected polygon POLYGON ((...))
Dispatched by 'square'
Predicted class 1
Probability 1.0

Detected polygon POLYGON ((...))
Dispatched by 'circle'
Predicted class 0
Probability 1.0

Detected polygon POLYGON ((...))
Dispatched by 'square'
Predicted class 1
Probability 1.0

Detected polygon POLYGON ((...))
Dispatched by 'circle'
Predicted class 1
Probability 1.0

Detected polygon POLYGON ((...))
Dispatched by 'square'
Predicted class 0
Probability 1.0
```

# Contributors

The idea behind the framework was first imagined by Jean-Michel Begon ([jm-begon](https://github.com/jm-begon)).
The workflow was further developed in the following master thesis [[http://hdl.handle.net/2268.2/1314]].