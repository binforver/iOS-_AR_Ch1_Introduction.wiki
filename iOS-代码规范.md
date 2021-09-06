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
1. 如果是单纯的协议，则采用驼峰命名法，首字母大写，后缀为"protocol"。示例：`SomeProtocol`
2. 如果是用来做代理的，则采用驼峰命名法，首字母大写，后缀为"delegate"。示例：`OrderCellDelegate`

* 协议方法名  


【1】 &emsp;或&#8195; //全角
【2】 &ensp;或&#8194; //半角
【3】 &nbsp;或&#160;  //半角之半角