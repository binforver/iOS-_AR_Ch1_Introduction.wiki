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

* `bool`类型命名时，使用`is`作为前缀  
```
var isMine: Bool = false
```

* 必要的时候使用`介词`,`_`和`默认值`  
```
extension UIBarButtonItem {
       public static func setImage(_ image: UIImage?, on target: UIViewController, selector: Selector, isLeft: Bool = false) -> UIBarButtonItem {
        
        return UIBarButtonItem.init()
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

* 使用// MARK: -和extension对代码按 功能/协议 分割。示例：  
```
  class Pirate {

    // MARK: - 实例属性

    private let pirateName: String

    // MARK: - 初始化

    init() {
        /* ... */
    }
  }

class <#Class#>: <#Class#> {
    // life cycle
    override func viewDidLoad() {
        super.viewDidLoad()
        
        baseSetting()
        
        initUI()
        
        sendNetworking()
    }
    
    // MARK: - Setter & Getter
}

//MARK: 通知回调，闭包回调，点击事件
extension <#Class#> {
    
}


//MARK: 网络请求
extension <#Class#> {
    
    func sendNetworking() { }
    
    func sendNetworking_one() { }
    
    func sendNetworking_two() { }
}

//MARK: UI的处理,通知的接收
extension <#Class#> {
    
    func baseSetting() {
        self.title = "<#...#>"
    }
    
    func initUI() {
        
    }
}

//MARK: 代理方法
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

* 使用显式类型和空集合。类型在赋值操作符的左边，空实例在赋值操作符的右边。  
> 错误示例：  
```
  var x = [String: Int]()
  var y = [Double]()
  var z = Set<String>()
  var mySet = MyOptionSet()
```

> 正确示例：  
```
  var x: [String: Int] = [:]
  var y: [Double] = []
  var z: Set<String> = []
  var mySet: MyOptionSet = []
```

* 可选类型拆包时，使用`if let`或`guard let`判断。  

* 多个可选类型拆包取值时，将多个`if let`或`guard let`判断合并。示例：  
```
  if let name = person.name, let age = person.age {
  }
```

* 尽量不要使用as!或try!，使用if let as?判断。示例：  
```
  if let name = person.name as? String {
  }
```

* 非全局常量要定义在类的里面，不要定义在类的外面。示例：  
```
  class ViewController: UIViewController {

    let cellID = "GirlCell"
    ...
  }
```
* 跨多行函数声明缩进时，参数名左对齐（不是冒号对齐）。示例：  
```
  func myFunctionWithManyParameters(parameterOne: String,
                                    parameterTwo: String,
                                    parameterThree: String) {

      print("\(parameterOne) \(parameterTwo) \(parameterThree)"
  }
```

&nbsp;多if语句时的缩进，看示例：  
```
  if myFirstVariable > (mySecondVariable + myThirdVariable)
    && myFourthVariable == .SomeEnumValue {
      // Xcode会自动缩进
      print("Hello, World!")
  }
```

* 基本上不要通过下标直接访问数组内容，如果可能使用如 `.first` 或 `.last`, 因为这些方法是非强制类型并不会崩溃。(如果需要通过下标访问数组内容，在使用前要做边界检查)  

* 推荐尽可能使用 `for item in items` 而不是 `for i in 0..<items.count` 遍历数组。  

* 不要使用 `+=` 或 `+` 操作符给数组添加新元素，使用性能较好的`.append()` 或`.appendContentsOf()`。  

* 如果需要声明数组基于其他的数组并保持不可变类型， 使用 `let myNewArray = [arr1, arr2].flatten()`，而不是`let myNewArray = arr1 + arr2`。  

* 总体上，我们推荐使用提前返回的策略，而不是`if`语句的嵌套。使用`guard`语句可以改善代码的可读性。示例：  
```
  // 推荐
  func eatDoughnut(atIndex index: Int) {
      guard index >= 0 && index < doughnuts else {
        // 如果 index 超出允许范围，提前返回。
        return
      }
      let doughnut = doughnuts[index]
      eat(doughnut)
  }

  // 不推荐
  func eatDoughnuts(atIndex index: Int) {
      if index >= 0 && index < donuts.count {
          let doughnut = doughnuts[index]
          eat(doughnut)
      }
  }
```

* 在解析可选类型时，推荐使用`guard`语句，而不是`if`语句，因为`guard`语句可以减少不必要的嵌套缩进。示例：  
```
  // 推荐
  guard let monkeyIsland = monkeyIsland else {
      return
  }
  bookVacation(onIsland: monkeyIsland)
  bragAboutVacation(onIsland: monkeyIsland)

  // 不推荐
  if let monkeyIsland = monkeyIsland {
      bookVacation(onIsland: monkeyIsland)
      bragAboutVacation(onIsland: monkeyIsland)
  }

  // 禁止
  if monkeyIsland == nil {
      return
  }
  bookVacation(onIsland: monkeyIsland!)
  bragAboutVacation(onIsland: monkeyIsland!)
```

* 如果你不确定`if`语句 和`guard`语句哪一个可读性更强，建议使用`guard`。  
```
  // if 语句更有可读性
  if operationFailed {
    return
  }
  // guard 语句这里有更好的可读性
  guard isSuccessful else {
    return
  }
  // 双重否定不易被理解 - 不要这么做
  guard !operationFailed else {
    return
  }
```

* 如果需要在2个状态间做出选择，建议使用`if`语句，而不是使用`guard`语句。  
```
  // 推荐
  if isFriendly {
      print("你好, 远路来的朋友！")
  } else {
      print("穷小子, 哪儿来的?")
  }

  // 不推荐
  guard isFriendly else {
      print("穷小子, 哪儿来的?")
      return
  }
  print("你好, 远路来的朋友!")
```

* 使用类型推断上下文，使用编译器推断上下文来编写简洁的代码。  
```
  // 推荐
  let selector = #selector(viewDidLoad)
  view.backgroundColor = .red
  let toView = context.view(forKey: .to)
  let view = UIView(frame: .zero)

  // 不推荐
  let selector = #selector(ViewController.viewDidLoad)
  view.backgroundColor = UIColor.red
  let toView = context.view(forKey: UITransitionContextViewKey.to)
  let view = UIView(frame: CGRect.zero)
```

* `as!` 尽量不要使用  
多用 `as？`和`??`可选给默认值的形式

* 常量的定义  
如无必要尽量放到类里面。避免污染命名空间。  
```
class Animal: NSObject {
    static let height: CGFloat = 100
}
```

* 遍历数组  
多用 `forin`或`map` `flatMap`等高级函数。  
```
        let array = [1, 2, 3, 4, 5, 6]
        
        for item in array {
            print(item)
        }
        
        for (index, item) in array.enumerated() {
            print(index,item)
        }
        
        array.map {
            print($0)
        }
```

* 行缩进  
缩进 4个空格代表一个缩进。 建议使用Xcode的缩进`Control + i`

* 当方法最后一个参数是Closure类型，调用时建议使用尾随闭包语法  
```
UIView.animateWithDuration(1.0) {
     self.myView.alpha=0
}
```

* 当函数的第一个参数构成整个语句的介词时（如，at, by, for, in, to, with 等），为第一个参数添加介词参数标签  
```
func login(with username: String?, password: String?) {
    //
}
```

* 懒加载用来细致地控制对象的生命周期，这对于想实现延迟加载视图的UIViewController特别有用  
```
// MARK: - 懒加载
private lazy var tableView: UITableView = {
    let tableView = UITableView.init(frame: CGRect.zero, style: .plain)
    tableView.separatorStyle = .none
    tableView.rowHeight = UITableViewAutomaticDimension
    tableView.estimatedRowHeight = 200
    tableView.dataSource = self
    tableView.delegate = self
    tableView.register(UINib(nibName: homeListCell, bundle: nil), forCellReuseIdentifier: homeListCell)
    return tableView
}()
```

* 单例  
```
class ControversyManager {
    static let shared = ControversyManager()
}
```

* 代码结尾不要使用分号;  
推荐  
`print("Hello World")`
不推荐
`print("Hello World");`

* 判断语句不用括号  
```
if value == 1 {
    /* ... */
}

if value == 1 && string == "test" {
    /* ... */
}
```

## 注释规范

* 需要注释的情况  
&nbsp; 1. 多含义的字段（status，type等）  
&nbsp; 2. 复杂的业务逻辑  
&nbsp; 3. 公共方法，公共类  

* 注释快捷键  
&nbsp; 1. 单行注释  
`“command + /”，即“⌘ + /”`  
&nbsp; 2. 多行注释  
`/** ... */`  
&nbsp; 3. 注释文档  
注释添加以后，在调用该函数时，按下“Option + 左键”，即“⌥ + 左键”,就能看到该函数的注释信息。  
`“command + Option + /”，即“⌘ + ⌥ + /”`  
&nbsp; 4. 注意区分 注释 和 带标记属性的注释  
`//` 和` /**/ `是注释 `///` 和`/** */`带有标记性质  
&nbsp; 5. 分组注释  
`//MARK: -你要写的注释`  
&nbsp; 6. todo注释  
`//TODO:需要接着 写得东西`  
&nbsp; 7. 警告注释  
`// FIXME:要解决的BUG`  

## 网络请求

1. Alamofire+HandyJSON+泛型封装的简单离散式网络框架  
离散式：  
即每个网络请求类都是一个对象，它的 URL 以及请求方式和响应方式 均不暴露给外部调用。只能内部通过 重载或实现协议 的方式来指定，例如ios中的YTKNetWork即是这种方式。思想是为每一个请求编写一个配置类，在该类中重写接口（协议）中定义的方法返回该网络请求需要的参数。  

2. 项目中处理网络请求的类，统一命名为: 'xxService'，比如‘HomeService’。  

3. 用来解析数据的模型优先使用Struct，Struct不能满足要求时，使用Class。


 


















