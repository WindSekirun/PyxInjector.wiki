Precondition: **Activity / Fragment will inherit *InjectActivity*, *InjectFragment*, *InjectSupportFragment* or your custom object**

Annotation Field with @OnLongClick, @OnLongClicks with View ID to find and invoke methods

```Java
@OnLongClick(R.id.btnDo)
private void clickDo() { // 1)
    Toast.makeText(getActivity(), "Clicked fragment", Toast.LENGTH_SHORT).show();
}

@OnLongClicks(value = {R.id.btnDo, R.id.btnDo2}, defaultReturn = true)
private void clickDo(View v) { // 2)
    Intent intent = new Intent(this, SecondActivity.class);
    intent.putExtra("name", "John");
    intent.putExtra("age", "17");
    startActivity(intent);
}
```

It support three mode of Injection
1. methods without parameter : You don't need to declare any parameter
2. methods with View parameter
3. defaultReturn : true if the callback consumed the long click, false (default or ignore) otherwise.