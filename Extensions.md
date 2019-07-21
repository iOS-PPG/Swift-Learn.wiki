- 为已存在的「类、结构体、枚举、协议」类型添加方法，不能重写已存在的方法
- 不能访问声明模型的源代码
- 类似 OC 中的 Category，区别于类目 Swift Extension 没有名字

### Extension
- 添加【计算实例属性】和【计算类型属性】
- 定义【实例方法】和【类型方法】
- 提供新的【初始化器】
- 定义下标
- 定义和使用新的嵌套类型
- 为存在类型遵循协议
- 提供扩展协议 ？？？？

### Extension Syntax

利用 extension 关键字声明扩展

```swift
extension SomeType {
  // new functionality to add to SomeType goes there
}
```

扩展存在类型遵循一个或多个协议

```swift
extension SomeType: SomeProtocol, AnotherProtocol {
  // implementation of protocol requirements goes here
}
```

泛型？？？

### 计算属性

```swift
extension Double {
  var km: Double { return self * 1_000.0 }
  var m : Double { return self }
  var cm: Double { return self / 100.0 }
  var mm: Double { return self / 1_000.0 }
  var ft: Double { return self / 3.28084 }
}
let aMarathon = 42.km + 195.m
print("A marathon is \(aMarathon) meters long")
// Print "A marathon is 42195.0 meters long"
```

> 不能添加存储属性，或者添加属性观察者

### 初始化器

- 可以添加遍历构造器，但是不能添加新的指定初始化器和去初始化器，这两者均只能在原始类实现中
- 如果是添加新的初始化器到值类型，并且为所有的存储属性添加默认值、没有定义任何自定义初始化器。可以调用默认的初始化器和成员构造器
- 如果为结构体的扩展新增一个初始化器在另外一个 module 中，新初始化器不能访问 self 除非在调用的初始化器在定义的 module 中  ????

```swift
struct Size {
  var width = 0.0, height = 0.0
}
struct Point {
  var x = 0.0, y = 0.0
}
struct Rect {
  var origin = Point()
  var size = Size()
}

let defaultRect = Rect()
let memberwiseRect = Rect(origin: Point(x: 2.0, y: 2.0), size: Size(width: 5.0, height: 5.0))

```

### 方法
扩展为存在的类型添加新的实例方法和类方法

```swift
extension Int {
  func repetitions(task: () -> Void) {
    for _ in 0..<self {
      task()
    }
  }
}
```
#### Mutating 实例方法
值类型（结构体、枚举方法）修改属性必须修饰实例方法 mutating

```swift
extension Int {
  mutating func square() {
      self = self * self
  }
}

var someInt = 3
someInt.square()
```

### 下标
扩展为存在类型添加新的 Subscript

```swift
extension Int {
  subscript(digitIndex: Int) -> Int {
    var decimalBase = 1
    for _ in 0..<digitIndex {
      decimalBase *= 10
    }
    return (self / decimalBase) % 10
  }
}
```

### 嵌套类型
为存在的「类、结构体、枚举」添加新的嵌套类型

```swift
extension Int {
  enum Kind {
    case negative, zero, positive
  }
  var kind: Kind {
    switch self {
    case 0:
        return .zero
    case let x where x > 0:
        return .positive
    default:
        return .negative
    }
  }
}
```
