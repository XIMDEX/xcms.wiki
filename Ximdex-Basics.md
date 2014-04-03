In order to have a first global idea about how Ximdex CMS works, we describe here a few _topics_ you must know about it.

### Ximdex CMS implemets its own MVC architecture
***
Ximdex CMS has a set of classes and interfaces which together implements the [Model-View-Controller software design pattern](http://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller).
The basic architecture is shown in the following image:

[Ximdex CMS MVC Architecture image]

This architecture is based on the [Zend framework](http://framework.zend.com/) and in [Mojavi3](http://www.mojavi.org/tag/mojavi-3/).

### Ximdex CMS is based on NodeTypes
***
All the documents in Ximdex CMS are stored in a **tree structure**, so we call them **nodes**. If a node doesn't contain other nodes, it's a terminal node or a leaf node.

Each node has an associated **NodeType** (see the complete [NodeTypes list](NodeTypes-list)). That NodeType defines what kind of node we are dealing with.

![Ximdex Tree Structure](https://dl.dropboxusercontent.com/s/fs4i1yupznxfkje/tree.png "Tree folder structure")

### Ximdex is MVC oriented: Actions on nodes
***
Each NodeType associates specific actions. This actions are the operations that you can do on your nodes (see the [Actions list](Actions-list) as reference).

![Ximdex Actions](https://dl.dropboxusercontent.com/s/t6un46nca5wd03k/actions.png "Actions on Server Node")

You will find these actions definitions on the **actions folder** (see [code structure](codestructure) for further information).

All the Ximdex's actions are structured in the same way: a main _PHP script_ which controls the action, a _Smarty template_ to show the information to the user and a _resource folder_ where we can store extra files like JS scripts or CSS files.

To learn more about Actions, visit the [Documentation]().

### Ximdex stores all the documents in XML
***
Ximdex improves the business processes of enterprises and organizations storing in XML all content and documents managed. 

![XML content](http://www.ximdex.com/images/github/xml.png)

### Ximdex builds its documents based on templates
***
One of the most important features of Ximdex is its template-oriented development. The structure of each document and its elements is completely free. Your choose how the documents' structure it's going to be.

Before you create documents you have to implement a pair of files: a _schema_ and a _transformation template_.

On the **schema** you must define all the existing elements that exists on your XML documents and the relations between them. For example, you can define an _address book_ that is built with _contact cards_, and each _contact card_ has a _name_, an _email_ and _telephone number_.

**Transformation Templates** are used to renderíze our raw XML content into the language we have defined for our website: PHP, HTML, JSP,...

Nowadays, we are using [RNG schema](http://relaxng.org) for schemas and [XSLT](http://www.w3.org/TR/xslt) for transformation templates.

See [here](templates_examples) some templates examples.

### Ximdex is totally aseptic with your web portal's languages
***
Ximdex is independent of the language you choose to build your website. Your documents are simple and easy XML formatted, so you decide what transformation you are going to apply. All depends on how you implement your _Transformation Templates_.

### Ximdex's features are expandable with modules
***
We also develop some modules that extends the Ximdex funcionality. We have _public (and free) modules_ like [ximNEWS](ximnews), [ximSYNC](ximsync) and [ximTAGS](ximtags). All of them are released with the Ximdex core and you are able to install them during the installation process.

Also, we have _private modules_. You can purchase them to increase the Ximdex goodies. Some examples:
* **ximRA**: Automatic references from the web for your content. Semantize your documents!
* **ximPUBLISHtools**: Reports and graphs to logging and monitorizing your publish process.
* **ximNOTA**: Create and store metadata related with your files (images, PDF documents,...).
* **xHawk**: .

### Take the control of everything with the Control Center
***
Ximdex provides a Control Center where you can manage all the basic parameters of your website: _languages_, _workflow_, _roles_, _users_, _groups_, ...

![Ximdex Control Center](http://www.ximdex.com/images/github/control.png)
