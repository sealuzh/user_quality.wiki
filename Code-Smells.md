## Detected Anti-patterns

| Metrics | Description |
|---------|-------------|
| Swiss Army Knife (**SAK**) | A *Swiss army knife* is a class with numerous interface signatures, resulting in a very complex class interface designed to handle a wide diversity of abstractions |
| Long Method (**LM**) | *Long methods* are implemented with much more lines of code than other methods. They are often very complex, and thus hard to understand and maintain|
| Member Ignoring Method (**MIM**) | In Android, when a method does not access an object attribute, it is recommended to use a static method because they are about 15%–20% faster than a dynamic invocation|
| No Low Memory Resolver (**NLMR**) | When the Android system is running low on memory, the system calls the method `onLowMemory()` of running activities, which are supposed to trim their memory usage. If this method is not implemented by the activity, the Android system kills the process in order to free memory, and can cause an abnormal termination of programs |
| Blob Class (**BLOB**) | A Blob class, also knows as *God class*, is a class with a large number of attributes and/or operations |
| Internal Getter/Setter (**IGS**) | On Android, fields should be accessed directly within a class to increase performance. The usage of an *internal getter* or a *setter* converts into a virtual invoke, which makes the operation three times slower than a direct access |
| Leaking Inner Class (**LIC**) | In Java, non-static inner and anonymous classes are holding a reference to the outer class, whereas static inner classes are not. This could provoke a memory leak in Android systems |
| Complex Class (**CC**) | A *complex class* is a class containing complex methods. Again, these classes are hard to understand and maintain and need to be refactored |

## How did we calculated these smells?

We relied on the Paprika tool, publicly available at this [link](https://github.com/GeoffreyHecht/paprika).

For further details about how Paprika analyses the source code in order to detect the code smells, please refers to this [document](https://hal.inria.fr/hal-01122754/document).