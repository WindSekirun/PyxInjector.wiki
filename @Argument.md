Precondition: **Fragment will inherit *InjectFragment*, *InjectSupportFragment* or your custom object**

Annotation Field with @Argument with Optional extra key to find and cast the corrsponding fragment arguments.

```Java
private @Argument String age = ""; // 1)
private @Argument("name") String name = ""; // 2)
```

It support two mode of Injecton

1. extra name == field name : You don't need to write extra key for this fragment arguments.
2. Explicit statement: You can write extra key for this fragment arguments.