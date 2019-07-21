# Swift Documentation
## Basic Markup
- 段落间用空行分隔
- 标记名称[方式数量]
	- 多行注释[1] :  /** …*/ 
	+ 单行注释[1] : ///…
	+ 无序列表[4] : -  + * 。 
	- 有序列表[3] : 1.  1)  (1)
- 头部可以在前面添加 # 或者在后面加 = OR - 
- 图片 和 链接
	- \![Alt text](d)
	- <http://example.com>

```swift
/**
   *Italic*, **Blod**, `Code`
		
   # First Class Header
   ## Second Class Header
 
   - perhaps don't nest
*/
```

## Summary && Description
首段文档注释为 Summary
其他内容都被分组到 Description

## Parameters & Return Values
单个参数
```swift
/**
   The description of the method
		
   - Parameter parameter: The description of the parameter
   - Throws: The description of the errors
		
   - Returns: The description of the return value
*/
```

多个参数
```swift
/**
   This is a multi-parameter method
		
   - Parameter 
     - parameter1: The description of the first parameter
     - parameter2: 需要传递一个怎样的参数
   - Throws: 什么时候抛出一个怎样的错误
		
   - Returns: 返回一个怎样的值
*/
```

## Code Block
```swift
/**
   `Shape` 实例的面积
		
   计算取决于该实例的形状。如果是三角形, `area` 将相当于:
		
      let height = triangle.calculateHeight()
      let area = triangle.base * height / 2
*/
var area: CGFloat { get }
```

```swift
/**
   `Shape` 实例的面积
		
   计算取决于该实例的形状。如果是三角形, `area` 将相当于:
		
   \```
   let height = triangle.calculateHeight()
   let area = triangle.base * height / 2
   \```
*/
var area: CGFloat { get }
```

## Additional Fields
### 算法/安全信息
- Precondition 先决条件
- Postcondition 后置条件
- Requires
- Invariant
- Complexity
- Important
- Warning
### 元数据
- Author
- Authors
- Copyright
- Date
- SeeAlso
- Since
- Version
### 一般注意事项 & 劝告
- Attention
- Bug
- Experiment
- Note
- Remark
- ToDo

## MARK/TODO/FIXME - Xcode Source Navigator
- // MARK : 类似于 #pragma - 
- // TODO:
- // FIXME: 

## Jazzy - Transforms Comments Into a Documentation
``` 
# cd the root of your project folder
gem install jazzy
jazzy
# generated documentation in `docs`
# default included public or open symbols
# use `--min-acl` to specify a different minimum ACL
# open index.html
```
