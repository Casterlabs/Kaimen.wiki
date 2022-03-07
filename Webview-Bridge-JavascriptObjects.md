`JavascriptObject`s are an easy way to bridge the gap between Java and the webview's Javascript context.


Example Usage:

```java
webview
    .getBridge()
    .defineObject("test", new JavascriptObject() {
        @JavascriptValue
        private int twelve = 12;

        @JavascriptFunction
        public long nanoTime() {
            return System.nanoTime();
        }

        @JavascriptFunction
        public void testThrow() {
            throw new IllegalStateException("Test throw.");
        }
});
```

![Demo](https://user-images.githubusercontent.com/33337309/157120486-2a2f391f-efdc-4567-87ea-62b8f52debb1.png)


Note that `await` is required for both functions and properties, since they IPC mechanism is asynchronous. If you wish, you may also pass functions and receive them as `JavascriptCallback` in Java. Calling `JavascriptCallback#invoke(WebviewBridge, Object... args)` will allow you to call these functions from Java.