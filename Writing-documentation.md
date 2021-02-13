This is how we go about writing documentation for Swift.

```Swift
/**
    Checks if first value is smaller than the first
    - parameter param1: Expected small number.
    - parameter param2: Expected large number.
    - returns: true if param1 is smaller than param2
 */
func isSmallerThan(param1: Int, param2: Int) -> Bool {
    param1 < param2
}
````

In Appcode

<img width="516" alt="image" src="https://user-images.githubusercontent.com/3371622/107838617-60088a00-6d6c-11eb-8549-c56737416a3b.png">


in Xcode

<img width="261" alt="image" src="https://user-images.githubusercontent.com/3371622/107838655-7ca4c200-6d6c-11eb-9ae9-30f298aab739.png">

[For more information checkout Markup Overview](https://developer.apple.com/library/archive/documentation/Xcode/Reference/xcode_markup_formatting_ref/index.html)