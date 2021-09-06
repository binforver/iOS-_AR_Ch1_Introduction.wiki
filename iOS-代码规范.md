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





