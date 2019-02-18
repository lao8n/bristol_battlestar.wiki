Taken from Effective Java by Joshua Bloch ([more detailed notes](https://github.com/HugoMatilla/Effective-JAVA-Summary))

### CREATING AND DESTROYING OBJECTS
1. Use STATIC FACTORY METHODS instead of constructors
2. Use BUILDERS when faced with many constructors
3. Enforce the singleton property with a private constructor or an enum type
4. Enforce noninstantiability with a private constructor
5. Avoid creating objects
6. Eliminate obsolete object references
7. Avoid finalizers
### METHODS COMMON TO ALL OBJECTS
8. Obey the general contract when overriding equals
9. Always override hashCode when you override equals
10. Always override toString
11. Override clone judiciously
12. Consider implementing Comparable
### CLASSES AND INTERFACES
13. Minimize the accessibility of classes and members
14. In public classes, use accessor methods, not public fields
15. Minimize Mutability
16. Favor composition over inheritance
17. Design and document for inheritance or else prohibit it.
18. Prefer interfaces to abstract classes
19. Use interfaces only to define types
20. Prefer class hierarchies to tagged classes
21. Use function objects to represent strategies
22. Favor static member classes over nonstatic
### GENERICS
23. Don't use raw types in new code
24. Eliminate unchecked warnings
25. Prefer lists to arrays
26. Favor generic types
27. Favor generic Methods
28. Use bounded wildcards to increase API flexibility
29. Consider typesafe heterogeneous containers
### ENUMS AND ANNOTATIONS
30. Use enums instead of int constants
31. Use instance fields instead of ordinals
32. Use EnumSet instead of bit fields
33. Use EnumMap instead of ordinal indexing
34. Emulate extensible enums with interfaces
35. Prefer annotations to naming patterns
36. Consistently use the Override annotation
37. Use marker interfaces to define types
### METHODS
38. Check parameters for validity
39. Make defensive copies when needed.
40. Design method signatures carefully
41. Use overloading judiciously
42. Use varargs judiciously
43. Return empty arrays or collections, not nulls
44. Write doc comments for all exposed API elements
### GENERAL PROGRAMMING
45. Minimize the scope of local variables.
46. Prefer for-each loops to traditional for loops.
47. Know and use libraries
48. Avoid float and double if exact answer are required
49. Prefer primitive types to boxed primitives
50. Avoid Strings where other types are more appropriate
51. Beware the performance of string concatenation
52. Refer to objects by their interface
53. Prefer interfaces to reflection
54. Use native methods judiciously
55. Optimize judiciously
56. Adhere to generally accepted naming conventions
### EXCEPTIONS
57. Use exceptions only for exceptional conditions
58. Use checked exceptions for recoverable conditions and runtime exceptions for programming errors
59. Avoid unnecessary use of checked exceptions
60. Favor the use of standard exceptions
61. Throw exceptions appropriate to the abstraction
62. Document all exceptions thrown by each method
63. Include failure-capture information in detail messages
64. Strive for failure atomicity
65. Don't ignore exceptions
### CONCURRENCY
66. Synchronize access to shared mutable data
67. Avoid excessive synchronization
68. Prefer executors and tasks to threads
69. Prefer concurrency utilities to wait and notify
70. Document thread safety
71. Use lazy initialization judiciously
72. Don't depend on thread scheduler
73. Avoid thread groups
### SERIALIZATION
74. Implement Serializable judiciously
75. Consider using a custom serialized form
76. Write readObject methods defensively
77. For instance control, prefer enum types to readResolve
78. Consider serialization proxies instead of serialized instances