
WDF autoloading follows a simple approach: Classes must be stored in files named `<lowercaseclassname>.class.php` where `<lowercaseclassname>` must not be full qualified, but the classname only.
Search paths for the autoloader are defined using the [classpath_add](functions_system_functions#6bf7b3c3e3fb22c853643abdeace6bae) function and searched in the order they were added.
