### Support
String / Character / Integer / Float
``` Swift
// 第一个字母大写
enum Planet {
     case mercury, venus, earth. mars, jupiter, saturn, uranus, neptune
}
```
### 声明与使用
```swift
// 不会隐式赋值 0、1、2、3
enum CompassPoint {
     case north
     case south
     case east
     case west
}

// 初始化一个 CompassPoint
var directionToHead = CompassPoint.west
// 重新设置不同的 CompassPoint 值，使用 "."
directionToHead = .east

// 匹配 switch
switch directionToHead {
    case .north:
        print("Lots of planets have a north")
    case .south:
        print("Watch out for penguins")
    case .east:
        print("Where the sun rises")
    case .west:
        print("Where the skies are blue")
}

```
### 获取枚举集合
```swift
enum Beverage: CaseIterable {
     case coffee, tea, juice
}

let numberOfChoices = Beverage.allCases.count
for bevarage in Beverage.allCases {
     print(beverage)
}
```

### 原生值 -- 唯一
```swift
enum ASCIIControlCharacter: Character {
// 支持 String / Character / Integer / Float
     case tab = "\t"
     case lineFeed = "\n"
     case carriageReturn = "\r"
}
```

### 隐式分配原生值
```swift
enum PlanetInteger: Int {
     case mercury = 1, venus, earth, mars, jupiter, saturn, uranus, neptune
}
// PlantInteger.mercury = 1, PlantInteger.venus = 2

// 字符串原生值默认是 case's name
enum CompassPointString: String {
     case north, south, east, west
}
```
### 原生值初始化
```swift
// 返回可选，因为不是每一个 rawValue 都能对应一个 case
let possiblePlanet = PlanetInteger(rawValue: 7)
let positionToFind = 11
if let somePlanet = PlanetInteger(rawValue: positionToFind) {
   switch somePlanet {
       case .earth:
          print("Mostly harmless")
       default:
          print("Not a safe place for humans")
   }
}else {
    print("There isn't a planet at position")
}
```

### 关联值
成员值和其他类型的值关联在一起，并且在使用该枚举时可以进行修改
```swift
enum Barcode {
    case upc(Int, Int ,Int, Int)
    case qrCode(String)
}
```

分配不同的值
```swift
var productBarcode = .upr(8, 85909, 51226, 3)
productBarcode = .qrCode("ABCDEFGHIJK")
```

在 switch 中提取每一个关联值，关联值可以提取为 var / let
```swift
switch productBarcode {
  case .upc(let numberSystem, let manufacturer, let product, let check):
    print("UPC: \(numberSystem), \(manufacturer), \(product), \(check)")
  case .qrCode(let productCode):
    print("QR code: \(productCode)")
}
```
如果一个枚举成员的所有关联值都被提取为常量或变量，可以只在成员前面修饰
```swift
switch productBarcode {
  case let .upc(numberSystem, manufacturer, product, check):
    print("UPC: \(numberSystem), \(manufacturer), \(product), \(check)")
  case let .qrCode(productCode):
    print("QR code: \(productCode)")
}
```

### 枚举递归
```Swift
// 递归 case 前面加 indirect
enum ArithmeticExpression {
     case number(Int)
     indirect case addition(ArithmeticExpression, ArithmeticExpression)
     indirect case multiplication(ArithmeticExpression, ArithmeticExpression)
}

// OR

// enum 前面加 indirect
indirect enum ArithmeticExpression {
     case number(Int)
     case addition(ArithmeticExpression, ArithmeticExpression)
     case multiplication(ArithmeticExpression, ArithmeticExpression)
}

let five = ArithmeticExpression.number(5)
let four = ArithmeticExpression.number(4)
let sum  = ArithmeticExpression.addition(five, four)
let product = ArithmeticExpression.multiplication(sum, ArithmeticExpression.number(2))
func evaluate(_ expression: ArithmeticExpression) -> Int {
     switch expression {
            case let .number(value):
                 return value
            case let.addition(left, right):
                 return evaluate(left) + evaluate(right)
            case let .multiplication(left, right):
                 return evaluate(left) * evaluate(right)
     }
}

```
