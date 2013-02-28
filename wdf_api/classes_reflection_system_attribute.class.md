# Classes in file reflection/system_attribute.class.php

##  class <a id='b9881ade1432a5fe4156fc29faa253ae'/>System_Attribute
Base class for WDF annotation implementation.	
All attributes must inherit this class and can the be noted as attributes to classes and/or methods like this:	
@attribute[classname(constructor arguments)]	
- note that an argument class is named MyFirstAttribute the classname may be MyFirst or MyFirstAttribute	
- note that the part in the brackets[] will be eval'd, so stay in PHP syntax in there.	
- note that you may leave out the brackets () if there are not required constructor arguments in your attribute	
sample	
@attribute[MyFirst('bla')]	
@attribute[MyFirstAttribute()]	
@attribute[MyFirst]	
	
Some more samples can be found at [System_Reflector::GetClassAttributes](classes_reflection_system_reflector.class#wiki-813acbbf331f7ddf4907ce89e1133482)

Subclasses: [PublicAttribute](classes_reflection_publicattribute.class#wiki-c18d5cded690ce3dc18a5d231052e216), [RequestParamAttribute](classes_reflection_requestparamattribute.class#wiki-3b979a957f9e8a5e775eab3d032c3a5d), [ResourceAttribute](classes_reflection_resourceattribute.class#wiki-dd7bc5b5307b8c55cf6110310bc47628)