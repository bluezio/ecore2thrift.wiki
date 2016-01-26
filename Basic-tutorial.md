In this tutorial, we will create the .thrift file for a simple blogging service from an Ecore metamodel written in the Emfatic language.

1. [Download and install](http://www.eclipse.org/downloads/) the latest Eclipse Modeling Tools distribution.
2. Start Eclipse and use "Help > Install new software..." to install Emfatic from its [update site](http://download.eclipse.org/emfatic/update/). You don't need to let Eclipse restart yet.
3. Install ecore2thrift from its [update site](http://bluezio.github.io/ecore2thrift/updates), and let Eclipse restart.
4. Create a new plain project with "File > New > Project... > General > Project", called `ecore2thrift.example`.
5. Create a `blog.emf` file within the project with "File > New > File".
6. Copy and paste [this fragment of Emfatic](https://github.com/bluezio/ecore2thrift/blob/master/uk.ac.york.mondo.ecore2thrift.examples/blog.emf) and save the file.
7. Within the "Package Explorer" or "Project Explorer" views, right-click on `blog.emf` and select "Generate Ecore Model".  `blog.ecore` will be produced. (Note: you can make this happen automatically when `blog.emf` is saved by enabling "Automatically create Ecore file when saving" in the Emfatic preferences page.)
8. Within the same view, right-click on the `blog.ecore` file and select "Generate Thrift IDL" to produce `blog.thrift`.
9. Use the [standard Thrift code generator](http://thrift.apache.org/) to produce the required code for your language.

  