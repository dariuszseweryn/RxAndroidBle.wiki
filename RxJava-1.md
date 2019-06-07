At the beginning the project used `RxJava 1`. That version is no longer supported — please update to the `RxJava 2 `version.

If you are migrating from `RxJava 1` you'll have to use new artifact:

Was:
```groovy
implementation "com.polidea.rxandroidble:rxandroidble:x.y.z"
```

Is:
```groovy
implementation "com.polidea.rxandroidble2:rxandroidble:x.y.z"
```

There is no migration guide however vanilla `RxJava1` -> `RxJava 2` guides apply well. You can read more about differences [here](https://github.com/ReactiveX/RxJava/wiki/What%27s-different-in-2.0).