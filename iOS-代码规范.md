## 命名规范
* 类名  
采用驼峰命名法，首字母大写, 示例：`HomeViewController `  

* 结构体名  
采用驼峰命名法，首字母大写，示例：`Coupon `  

* 变量名  
采用驼峰命名法，首字母小写，示例：`pageNumber `  

* 枚举名  
采用驼峰命名法，首字母大写，示例：`OrderStatus `  

* 枚举值名  
采用驼峰命名法，首字母小写。一般情况下一个单词就可以。示例：  
```
  enum OrderStatus: Int {
      case normal
      case expired
      case paid
  }
```

* 全局常量名  
采用驼峰命名法，首字母大写，并用小写的项目缩写名为前缀。如“微信”项目名的小写缩写为“wx”, 示例：  
`let weAnimationDuration: TimeInterval = 0.25`
* 全局函数名  
采用驼峰命名法，首字母小写，并用小写的项目缩写名+下划线为前缀。如“微信”项目名的小写缩写为“wx”, 前缀即“wx_”，示例：
```
    func we_checkLogin() -> Bool {
      ...
    }
```

* 协议名  
&nbsp;1. 如果是单纯的协议，则采用驼峰命名法，首字母大写，后缀为"protocol"。示例：`SomeProtocol`  
&nbsp;2. 如果是用来做代理的，则采用驼峰命名法，首字母大写，后缀为"delegate"。示例：`OrderCellDelegate`

* 协议方法名  
采用驼峰命名法，首字母小写。在创建一个代理方法时，第一个未命名的参数应该是代理源。（UIKit中有很多这样的例子），示例：  
```
  // 推荐：
  func namePickerView(_ namePickerView: NamePickerView, didSelectName name: String)
  func namePickerViewShouldReload(_ namePickerView: NamePickerView) -> Bool

  // 不推荐
  func didSelectName(namePicker: NamePickerViewController, name: String)
  func namePickerShouldReload() -> Bool
```

* 可选协议方法名  
使用`@objc`+`optional`关键字，示例：  
```
  @objc protocol OrderCellDelegate: class {
      // 除了自身对象之外，还有操作的控件作为参数
      func orderCell(cell: weOrderCell, didClick checkButton: UIButton)
      // 只有自身对象作为参数
      @objc optional func orderCellDidClickCheckButton(cell: weOrderCell)
    }
```

* 代理变量名
统一使用"delegate"，并用weak修饰（如果需要除class之外的类型实现，则可不用）。示例：  
`weak var delegate: OrderCellDelegate?`

* 控制器类名  
要求同类名，但要以“ViewController”结尾，示例：`OrderViewController`

* 视图类名  
要求同类名，但要以“View”结尾，示例：`OrderDetailView`

* 模型类名  
要求同类名，但要以“Modal”结尾，示例：`OrderModal`  

* 控件名  
需要在名称中指明控件的类型，不要使用lbl或btn等缩写，示例：`nameLabel`, `confirmButton`

* 资源文件名  
&nbsp;1. 图片资源需要在名称中加上功能模块名，防止重复，示例：`img_home_right_arrow`，`img_order_locate`  
&nbsp;2. 声音资源名称表明用途即可，示例：`qr_sound`  

* 闭包名  
要求同类名，但要以"closure"结尾，示例：`OrderViewClosure`

* 扩展文件名  
文件名后加上项目缩写，示例：`UILabel+Extension(we).swift`  

* 扩展方法名  
采用驼峰命名法，首字母小写，并用小写的项目缩写名+下划线为前缀。如“微信”项目名的小写缩写为“wx”, 前缀即“wx_”，示例：  
```
  extension UIView {
      /// 移除所有子控件
      func wx_removeAllSubviews() {
          ...
      }
  }
```
* 命名应该具有描述性和清晰的  
```
// 推荐
class RoundAnimatingButton: UIButton { /* ... */ }
// 不推荐
class CustomButton: UIButton { /* ... */ }
```

* 不要缩写，简写命名，或用单个字母命名  
```
  // 推荐
  class RoundAnimatingButton: UIButton {
    let animationDuration: NSTimeInterval
    func startAnimating() {
      let firstSubview = subviews.first
    }
  }

  // 不推荐
  class RoundAnimating: UIButton {
    let aniDur: NSTimeInterval
    func srtAnmating() {
      let v = subviews.first
    }
  }
```

## 编码格式

* 尽可能的多使用`let`，少使用`var`  
* 二元运算符(+, ==, 或->)的前后都需要添加空格，左小括号后面和右小括号前面不需要空格。  
```
  let myValue = 20 + (30 / 2) * 3

  if 1 + 1 == 3 {
    fatalError("The universe is broken.")
  }

  func pancake() -> Pancake {
    ...
  }
```

* 逗号后面要加一个空格，示例：  
`var nums = [1, 2, 3, 4]`

* 左大括号不用另起一行，并与之前的元素相隔一个空格。
```
  class SomeClass {
    func someMethod() {
      if x == y {
        ...
      } else {
        ...
      }
    }
  }
```
* 注释的双斜杠跟注释内容之间隔一个空格。示例：`// 我是注释`  

* 尽量不使用`self.`，除非方法参数名与属性同名。  

* 使用 `// MARk:` -按功能为一个文件中的代码分块, 下面一行保留为空行。示例：  
```
  class Pirate {

    // MARK: - 实例属性

    private let pirateName: String

    // MARK: - 初始化

    init() {
        /* ... */
    }
  }
```

* 使用扩展来实现协议方法。示例：  
```
  extension ViewController: OrderCellDelegate {

      func orderCell(cell: OrderCell, didClick checkButton: UIButton) {
          ...
      }
  }
```

* 使用`@available(iOS 10.0, *)`来标明起始系统版本号  

* 为同一对象的各属性赋值时，等号‘=’对齐。示例：  
```
  let my = MyClass()
  my.name     = "张四"
  my.age      = 10
  my.address  = "望京绿地中心"
```

* 尽可能避免使用强制转换和强制解包。  

* 使用4个空格进行缩进。  

* 每行最多160个字符，避免一行过长。(Xcode->Preferences->Text Editing->Page guide at column: 设置成160即可)  

* 在使用一些语句如`else`，`catch`等紧随代码块的关键词的时候，确保代码块和关键词在同一行。下面`if/else` 和 `do/catch`的例子。示例：  
```
  if someBoolean {
    // something you want
  } else {
    // something you don't want
  }

  do {
    let fileContents = try readFile("filename.txt")
  } catch {
    print(error)
  }
```

* 推荐把访问修饰符放到第一个位置。  
```
  // 推荐
  private static let kMyPrivateNumber: Int
  // 不推荐
  static private let kMyPrivateNumber: Int
```

* case 语句 应和 switch 语句左对齐，并在 标准的 default 上面。  
```
  switch problem {
  case .attitude:
    print("At least I don't have a hair problem.")
  case .hair:
    print("Your barber didn't know when to stop.")
  case .hunger(let hungerLevel):
    print("The hunger level is \(hungerLevel).")
  }
```

* 当在写一个变量类型，一个字典里的主键，一个函数的参数，遵从一个协议，或一个父类，不用在分号前添加空格。  
```
  // 指定类型
  let pirateViewController: PirateViewController
  // 字典语法(注意这里是向左对齐而不是分号对齐)
  let ninjaDictionary: [String: AnyObject] = [
    "fightLikeDairyFarmer": false,
    "disgusting": true
  ]
  // 调用函数
  someFunction(someArgument: "Kitten")
  // 父类
  class PirateViewController: UIViewController {
    ...
  }
  // 协议
  extension PirateViewController: UITableViewDataSource {
    ...
  }
```

## 语法规范






作者：悟饭哪
链接：https://www.jianshu.com/p/59176fe81377
来源：简书
著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。










