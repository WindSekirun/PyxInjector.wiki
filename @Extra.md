Precondition: **Activity will inherit *InjectActivity* or your custom object**

Annotation Field with @Extra with Optional extra key to find and cast the corresponding intent extras.

```Java
private @Extra String age = ""; // 1)
private @Extra("name") String name = ""; // 2)
```

It support two mode of Injecton

1. extra name == field name : You don't need to write extra key for this intent extras
2. Explicit statement: You can write extra key for this intent extras