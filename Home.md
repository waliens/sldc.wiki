# SLDC framework

SLDC stands for **S**egment **L**ocate **D**ispatch **C**lassify. This framework aims at facilitating the development of algorithms for detecting objects in multi-gigapixel images. Particularly, it provides algorithm developers with a structure to define problem-dependent components of their processing  workflow (i.e. segmentation and classification) in a concise way. Every other concerns such as parallelization and large image handling are encapsulated by the framework. It also features a powerful and customizable logging system and some components to apply several workflows one after another on a same image.

* [Basic workflows](https://github.com/waliens/sldc/wiki/Workflows) 
* [Using builders](https://github.com/waliens/sldc/wiki/UsingBuilders)
* [Chaining workflows](https://github.com/waliens/sldc/wiki/ChainingWorkflows)
* Example 1: [using a single workflow](https://github.com/waliens/sldc/wiki/SingleWorkflowExample)
* Example 2: [using a workflow chain](https://github.com/waliens/sldc/wiki/WorkflowChainExample)


# Contributors

The idea behind the framework was first imagined by Jean-Michel Begon ([jm-begon](https://github.com/jm-begon)).
The workflow was further developed in the following master thesis [[http://hdl.handle.net/2268.2/1314]].