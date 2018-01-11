Precondition: **Activity / Fragment will inherit *InjectActivity*, *InjectFragment*, *InjectSupportFragment* or your custom object**

Annotation Field with @OnClick, @OnClicks with View ID to find and invoke methods

```Java
@OnClick(R.id.btnDo)
private void clickDo() { // 1)
    Toast.makeText(getActivity(), "Clicked fragment", Toast.LENGTH_SHORT).show();
}

@OnClicks({R.id.btnDo, R.id.btnDo2})
private void clickDo(View v) { // 2)
    Intent intent = new Intent(this, SecondActivity.class);
    intent.putExtra("name", "John");
    intent.putExtra("age", "17");
    startActivity(intent);
}
```

It support two mode of Injection
1. methods without parameter : You don't need to declare any parameter
2. methods with View parameter

### Since 1.2.0

it support 'preventing double click' according to [Issue #4](https://github.com/WindSekirun/PyxInjector/issues/4).

```
@OnClick(value = R.id.txtName2, preventDouble = true)
private void clickName(View v) {
    Log.e(MainActivity.class.getSimpleName(), "click name");
}

@OnClick(value = R.id.txtName2, preventDouble = true, clickedTime = 200)
private void clickName(View v) {
    Log.e(MainActivity.class.getSimpleName(), "click name");
}
```

it available in @OnClick, @OnClicks.

* value: resources id
* preventDouble: turn on 'preventing double click'
* clickedTime: checking time of 'preventing double click'

you can set these values in Global.

* preventDouble:  ```RecentlyClicked.setPreventDoubleFeature(true);```
* clickedTime: ```RecentlyClicked.setRecentlyClickedDelay(600);```

also you can manually check by ```RecentlyClicked.isRecentlyClicked(view);```
