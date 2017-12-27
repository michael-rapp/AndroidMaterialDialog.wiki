As already mentioned, a dialog, which is created by a `MaterialDialog.Builder` may contain up to three buttons. These buttons, which are refered to as "negative button", "neutral button" and "positive button", are added to the dialog in this particular order from left to right. For adding each of these buttons to the dialog, two dedicated methods exist. One of them allows to specify the button's text as an instance of the type `CharSequence`, the other one allows to pass the resource id of a string resource. All of these methods are listed below:

```
setNegativeButton(CharSequence, OnClickListener):Builder
setNegativeButton(int, OnClickListener):Builder
setNeutralButton(CharSequence, OnClickListener):Builder
setNeutralButton(int, OnClickListener):Builder
setPositiveButton(CharSequence, OnClickListener):Builder
setPositiveButton(int, OnClickListener):Builder
```

The second parameter of all methods shown above allows to pass a listener, which therefore must implement the interface `DialogInterface.OnClickListener`, to the button. The listener is invoked when the user closes the dialog by clicking the corresponding button. A null reference can be passed to the methods, if no listener should be invoked. Even if no listener is registered, the dialog will be closed when the button is clicked.

## 3.1 Stacked buttons

By default the dialog's buttons are aligned horizontally, but as the "Material Design" guidelines introduced an alternative way of aligning a dialog's buttons, the builder's method `stackButtons(boolean):Builder` can be used to align the buttons vertically. The following screenshots shows a dialog, whose buttons are stacked:

![](https://github.com/michael-rapp/AndroidMaterialDialog/blob/master/doc/images/example-stacked-buttons.png)