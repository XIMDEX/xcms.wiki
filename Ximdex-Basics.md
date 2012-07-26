In order to have a first global idea about how Ximdex works, we describe here a few _topics_ you must know about **Ximdex CMS**.

### Ximdex is based on NodeTypes

All the documents in Ximdex are stored in a **tree structure**, so we call them **nodes**. Also, each node has a **NodeType** associated (see the [NodeTypes list](NodeTypes-list)). That NodeType defines what kind of node we've got.

### Ximdex is MVC oriented: Actions on nodes

For each NodeType, Ximdex associates some specific actions. This actions are the operations that you can do on your nodes. You can see the [Actions list](Actions-list) as reference.

You will find these actions definitions on the **actions folder** (see [code structure](codestructure) for further information).

### Ximdex builds his documents based on templates
One of the most important features of Ximdex is its template-oriented development. Before you create documents you have to implement a pair of templates: a visual template and a transformation template.

Once you ga

Nowadays, we are using [RNG schema](http://relaxng.org) for visual templates and [XSLT](http://www.w3.org/TR/xslt) for transformation templates.

### Ximdex's features are expandable with modules

We also develop some modules that extends the Ximdex funcionality. We have _public (and free) modules_ like [ximNEWS](ximnews), [ximSYNC](ximsync) and [ximTAGS](ximtags). All of them are released with the Ximdex core and you are beable to install them during the installation process.

Also, we have _private modules_. You can purchase them to increase the Ximdex goodies. Some examples:
* **ximRA**: Automatic references from the web for your content. Semantize your documents!
* **ximPUBLISHtools**: Reports and graphs to logging and monitorizing your publish process.
* **ximNOTA**: Create and store metadata related with your files (images, PDF documents,...).