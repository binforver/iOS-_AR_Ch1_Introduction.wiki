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
&nbsp;或&#160; 1. 如果是单纯的协议，则采用驼峰命名法，首字母大写，后缀为"protocol"。示例：`SomeProtocol`
&nbsp;或&#160; 2. 如果是用来做代理的，则采用驼峰命名法，首字母大写，后缀为"delegate"。示例：`OrderCellDelegate`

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
