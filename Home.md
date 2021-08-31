# Grooview
Welcome to the grooview wiki!

Grooview is a Groovy library allowing to create Android UIs in a simple and intuitive way. It can be useful to quickly test UIs, as it don't need to have any XML files and/or activities, Android manifest, etc...

This library was inspired from [GroovyFX](https://github.com/groovyfx-project/groovyfx), but binds the Android View API instead.

You can use it in the  [Grooview Example app](https://github.com/tambapps/grooview/tree/master/GrooviewExample) or in the [Android Groovy Shell](https://play.google.com/store/apps/details?id=com.tambapps.android.grooidshell) (coming soon).


Grooview allows to create UIs by specifying View graphs. Each node corresponds to a [View](https://developer.android.com/reference/android/view/View), and a node may have children (defined in a child closure) if it corresponds to a [ViewGroup](https://developer.android.com/reference/android/view/ViewGroup). 

```groovy
Grooview.show {
  relativeLayout(width: match_parent, height: match_parent) {
    textView(text: 'Hello Grooview!', centerInParent: true)
  }
}
```

# Building views

## set View properties
All view properties that have setters can be set in Grooview. There is also some additional properties 

### Additional properties
- `width` : sets the layout param width (in pixels, or `match_parent`, or `wrap_content`)
- `height` : sets the layout param height (in pixels, or `match_parent`, or `wrap_content`)
- `rippleEffect` : sets the view clickable and adds a ripple effect when clicking on it

### Threads
The views are built in a background thread but ALL View properties are set in the main thread, using [Activity.runOnUiThread](https://developer.android.com/reference/android/app/Activity#runOnUiThread(java.lang.Runnable)), so you don't have to worry about performing network operations while building the Grooview **except** in Android callbacks. For example, if you want to set a ClickListener for a view

```groovy
view(onClickListener: { doSomething() })
```

The click listener will be executed on the main thread, as it is directly triggered by the Android API.

## Use device-specific dimensions
You can easily convert SP, DP into pixels with the `PixelCategory`, a [Groovy category](https://docs.groovy-lang.org/latest/html/api/groovy/lang/Category.html)

```groovy
// initializing dimensions
use (PixelCategory) {
  width = 50.dp
  height = 90.dp
  textSize = 16.sp
}
// building view
Grooview.show {
  relativeLayout(width: width, height: height) {
    textView(text: 'Hello Grooview!', centerInParent: true, textSize: textSize)
  }
}
```

## use ID with your Views
TODO talk about setting and using IDs

## RelativeLayout
TODO talk about how to set rules

## ListView
TODO talk about how is handled child closure


## Making toasts
Just call the `toast()` function

```groovy
toast("Here is a toast")
```

# ShowCase
TODO Add GIF screenshots


