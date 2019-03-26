### Swift 5.0 릴리즈

##### Result Type

- now
```swift
let result = Result { try String(contentsOfFile: someFile) } 
```

- 이렇게 사용 가능, 결과를 Result로 감싸서 사용 가능
- functional programming 할 때 error chaining 같을 때 유용하 것 같다.
- [Result 활용법](https://www.hackingwithswift.com/articles/161/how-to-use-result-in-swift)

#### Raw Strings
- before
```swift
print("<a href=\"\(url)\" title=\"Apple Developer\">")
```

- now 
```swift
print(#"<a href="\#(url)" title="Apple Developer">"#)
```


```swift
let answer = 42
let dontpanic = #"The answer to life, the universe, and everything is \#(answer)."#
```

- escaping 을 안해도 된다는 장점은 있음. 특별한 상황에서 유용할 듯


#### Customizing string interpolation
- now
```swift
struct User {
    var name: String
    var age: Int
}

extension String.StringInterpolation {
    mutating func appendInterpolation(_ value: User) {
        appendInterpolation("My name is \(value.name) and I'm \(value.age)")
    }
}

let user = User(name: "Guybrush Threepwood", age: 33)
print("User details: \(user)")
```

- 편할때가 있긴 한데... 
- [CustomStringConvertible](https://developer.apple.com/documentation/swift/customstringconvertible/1539130-description) 을 써도 될 것 같긴 하고...

#### New BinaryInteger — isMultiple
- before
```swift
// Swift:
7 % 2 == 1 // true
-7 % 2 == 1 // false. -7 % 2 evaluates to -1
// Ruby and Python
7 % 2 == 1 // true
-7 % 2 == 1 // true
```

- now
```swift
let rowNumber = 4

if rowNumber.isMultiple(of: 2) {
    print("Even")
} else {
    print("Odd")
}
```

- 음수일 때 문제가 있긴 했으나 ... 이것도 잘


#### count(where:)

- **xcode 10.2에서 제거 됐다고 함.**

- before
```swift
let scores = [100, 80, 85]
let passCount = scores.filter { $0 >= 85 }.count
```

- now
```swift
let scores = [100, 80, 85]
let passCount = scores.count { $0 >= 85 }
```

- 코드가 좀 깔끔해지긴 하는데 

####  @dynamicCallable attribte
- now
```swift
@dynamicCallable struct ToyCallable {
    func dynamicallyCall(withArguments: [Int]) {}
    func dynamicallyCall(withKeywordArguments: KeyValuePairs<String, Int>) {}
}

let x = ToyCallable()

x(1, 2, 3)
// Desugars to `x.dynamicallyCall(withArguments: [1, 2, 3])`

x(label: 1, 2)
// Desugars to `x.dynamicallyCall(withKeywordArguments: ["label": 1, "": 2])`
```

- 잘 모르겠음
- 유용하게 사용하는 코드를 봐야 알게 될 것 같음

####  본인을 참조하는 WritableKeyPath 추가
```swift
let id = \Int.self
var x = 2
print(x[keyPath: id]) // Prints "2"
x[keyPath: id] = 3
print(x[keyPath: id]) // Prints "3"
```

- 전체 입력값 참조하는 KeyPath가 없었는데 (자신을 참조하는) .self KeyPath가 추가됨 

#### enum 에 가변 변수 열거형 사용 불가
- before
```swift
enum X {
    case foo(bar: Int...) 
}
 func baz() -> X {
    return .foo(bar: 0, 1, 2, 3) 
} 
``` 

- now 
```swift
enum X {
    case foo(bar: [Int]) 
} 
 func baz() -> X {
    return .foo(bar: [0, 1, 2, 3]) 
} 
```

- 의도되지 않았던 것이라 막았다고 함.
- 대신 배열을 전달하는것이 가능해짐

#### Set, Dictionary 가 생성될 때 다른 seed를 가지게 됨
```swift
let a: Set<Int> = [1, 2, 3, 4, 5]
let b: Set<Int> = [1, 2, 3, 4, 5]
a == b  // true
print(a) // [1, 4, 3, 2, 5]
print(b) // [4, 2, 5, 1, 3]
```

- 생성 될 때 원래 비슷했었나봄. 앞으로 생성 할 때 순서가 더 달라질거라고 함.

#### Sequence는 SubSequence Associated type을 갖지 않음.

> The Sequence protocol no longer has a SubSequence associated type. Methods on Sequence that previously returned SubSequence now return concrete types. For example, suffix(_:) now returns an Array. (45761817)

- suffix(_:) 은 Array 를 return 함
- string 관련 메소드가 좀 간단해졌을 것 같음.
- 테스트 해봐야 함

#### < 컴파일 조건에 추가 됨
```swift
#if swift(<4.2)
// This will only be executed if the Swift version is less than 4.2.
#endif

#if compiler(<4.2)
// This will only be executed if the Swift compiler version is less than 4.2.
#endif
```

- 기존에 >= 만 있었는데 유용할 것 같음

### compactMapValues

- before
```swift
let d: [String: String?] = ["a": "1", "b": nil, "c": "3"]
let r1 = d.filter { $0.value != nil }.mapValues { $0! }
let r2 = d.reduce(into: [String: String]()) { (result, item) in result[item.key] = item.value }
// r1 == r2 == ["a": "1", "c": "3"]
```

- now 
```swift
let d: [String: String?] = ["a": "1", "b": nil, "c": "3"]
let r4 = d.compactMapValues({$0})
// r4 == ["a": "1", "c": "3"]
```

- 기존 array 에만 사용하던 compactValues가 dictionary 에도 추가 됨

#### Optional Try
```swift
// Swift 4: 'Int??'
// Swift 5: 'Int?'
let result = try? database?.countOfRows(matching: predicate)


// Swift 4: 'String??'
// Swift 5: 'String?'
let myString = try? String(data: someData, encoding: .utf8)
    
// Swift 4: '[String: Any]??'
// Swift 5: '[String: Any]?'
let dict = try? JSONSerialization.jsonObject(with: data) as? [String: Any]
```

- 기존에 optional 로 나오는게 2중 optional로 나와서 사용하기 귀찮았는데 좋아진 듯

#### No Async Await pattern
```swift
func processImageData(completionBlock: (result: Image) -> Void) {
   loadWebResource("dataprofile.txt") { dataResource in
      loadWebResource("imagedata.dat") { imageResource in
         decodeImage(dataResource, imageResource) { imageTmp in
            dewarpAndCleanupImage(imageTmp) { imageResult in
               completionBlock(imageResult)
             }
          }
       }
    }
}
```
이런 코드를 ->

```swift
func processImageData() async -> Image {
    let dataResource = await loadWebResource("dataprofile.txt")
    let imageResource = await loadWebResource("imagedata.dat")
    let imageTmp = await decodeImage(dataResource, imageResource)
    let imageResult = await dewarpAndCleanupImage(imageTmp)
    return imageResult
}
```

- **이렇게 바꾸자는 논의가 있었으나 도입되지 않음.**
- funtional programming 과는 어울리지 않는 다는 이유 때문일까 ..?


### Ref.
- https://developer.apple.com/documentation/xcode_release_notes/xcode_10_2_release_notes/swift_5_release_notes_for_xcode_10_2
- https://www.hackingwithswift.com/articles/126/whats-new-in-swift-5-0

// 내용이 약간 틀린게 있는 듯. 애플 문서에서는 count(:where)는 삭제 됐다는데 소개되고 있음.
- https://hackernoon.com/swift-5-0-whats-new-whats-changed-and-whats-missing-65d3fbf46f4