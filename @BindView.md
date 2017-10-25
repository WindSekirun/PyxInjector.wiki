Precondition: **Activity / Fragment will inherit *InjectActivity*, *InjectFragment*, *InjectSupportFragment* or your custom object**

Annotation Field with @BindView with Optional View ID for PyxInjector to find and cast the corresponding view.

```Java
private @BindView TextView mTxtName; // 1)
private @BindView TextView txtName2; // 2)
private @BindView(R.id.txtName3) TextView txtName3; // 3)
```

It support three mode of Injection

1. resource id != field name with Config - PREFIX_M : You don't need to write View ID for this view
2. resource id == field name : You don't need to write View ID for this view
3. Explicit statement : You can write View ID for this view
