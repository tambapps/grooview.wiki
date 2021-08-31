Welcome to the grooview wiki!

Grooview is a Groovy library allowing to create Android UIs in a simple and intuitive way. It can be useful to quickly test UIs, as it don't need to have any XML files and/or activities, Android manifest, etc...

This library was inspired from [GroovyFX](https://github.com/groovyfx-project/groovyfx), but binds the Android View API instead.


You can use it in the  [Grooview Example app](https://github.com/tambapps/grooview/tree/master/GrooviewExample) or in the [Android Groovy Shell](https://play.google.com/store/apps/details?id=com.tambapps.android.grooidshell) (coming soon).

# Basic concepts

Grooview allows to create UIs by specifying View graphs. Each node corresponds to a [View](https://developer.android.com/reference/android/view/View), and a node may have children if it corresponds to a [ViewGroup](https://developer.android.com/reference/android/view/ViewGroup). 

```groovy
Grooview.show {
  relativeLayout(width: match_parent, height: match_parent) {
    textView(text: 'Hello Grooview!', centerInParent: true)
  }
}
```



