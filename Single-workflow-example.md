# Single workflow example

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