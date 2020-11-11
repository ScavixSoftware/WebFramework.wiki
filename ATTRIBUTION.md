
WDF let's you define attributes for classes and methods.
They are used to fine-tune resource management (css, less, images,...) and to control the request-to-argument mapping.
Attributes are defined in DocComment and only recognized there.
They follow the syntax `@attribute[<name>(<args>)]` where `<name>` defines the attribute and `<args>` it's constructor arguments.
Each argument is in fact a subclass of the [WdfAttribute](classes_reflection_wdfattribute.class) class.
Currently WDF supports these attributes, but you may extend for your own need:
* [RequestParamAttribute](classes_reflection_requestparamattribute.class)
* [PublicAttribute](classes_reflection_publicattribute.class)
* [ResourceAttribute](classes_reflection_resourceattribute.class)
* [[Link Text|classes_reflection_resourceattribute.class]]
