In order to have a first global idea about how Ximdex works, we describe here a few _topics_ you must know about **Ximdex CMS**.

## Ximdex is based on NodeTypes

All the documents in Ximdex are stored in a **tree structure**. So we call them **nodes**. Also, each node has a **NodeType** associated (see the [NodeTypes list](wiki/NodeTypes-list)). 

## Ximdex is MVC oriented: Actions

For each NodeType, Ximdex associates some specific actions. This actions are the operations that you can do on your nodes. You can see the [Actions list](wiki/actionslist) as reference.

You will find these actions definitions on the **actions folder** (see [code structure](wiki/codestructure) for further information).

## Ximdex builds his documents based on templates
One of the most important features of Ximdex is its template-oriented development. Before you create documents you have to implement a pair of templates: a visual template and a transformation template.

Nowadays we are using [RNG schema](http://relaxng.org) for visual templates and [XSLT](http://www.w3.org/TR/xslt) for transformation templates.

## Ximdex's features are expandable with modules

We also develop some modules that extends the Ximdex funcionality. We have _public (and free) modules_ like [ximNEWS](wiki/ximnews), [ximSYNC](wiki/ximsync) and [ximTAGS](wiki/ximtags). All of them are released with the Ximdex core and you are beable to install them during the installations process.

Also, we have _private modules_. You can adquire them to increase the 