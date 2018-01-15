Precondition: **Activity / Fragment will inherit *InjectActivity*, *InjectFragment*, *InjectSupportFragment* or your custom object**

Annotation Field with @OnCheckChange with View ID to find and invoke CompoundButton.OnCheckedChangeListener.onCheckedChanged (CompoundButton buttonView, boolean isChecked)
                                                                                                            
```Java
@OnCheckChange(R.id.checkBox)
private void changeCheckBox(CompoundButton view, boolean isChecked) {
    txtName3.setText(String.format("changeCheckBox:: isChecked = %s", String.valueOf(isChecked)));
}
```
