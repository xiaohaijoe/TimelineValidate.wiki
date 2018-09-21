# TimelineValidate
TimelineValidate是一个基于node.js数据验证器，提供了丰富的类型校验，只需简单的几行，就可以完成数据校验<br>
不管是node.js后台开发，还是web前端开发，都可以使用该验证器进行数据校验。

## 主要特性：
1. 提供丰富的验证规则
2. 可自定义规则
3. 提供静态调用方法

## 使用方法：
1. cnpm install
2. npm run dev

## 基本使用
```
let rule =[
  ['name', 'require|max:25'],
  ['email', 'email']
]
let validate = new Validate(rule);
let data = {
    'name': 'hello world',
    'email': 'hijack@xiaohaijoe.com'
}
if (!validate.check(data)) {
    console.log(validate.getError());
}
```

### 设置规则
规则定义支持下面两种方式：
```
// 对于一个字段可以设置多个验证规则，使用|分割。
let rule = [
    ['name', 'require|max:25'],
    ['email', 'email']
]
let validate = new Validate(rule);
```
```
// 或者采用数组方式定义多个规则（适用于你的验证规则中有|的情况）:
let rule = [
     ['name', ['require', 'max:25']],
     ['email', 'email']
]
let validate = new Validate(rule);
```

### 错误信息
如果没有定义任何的验证提示信息，系统会显示默认的错误信息，例如：
```
let rules = [
    ['name', 'require|max:25'],
    ['age', 'number|between:1,120'],
    ['email', 'email'],
];
let validate = new Validate(rules)
let data = {
    'name': 'hello world',
    'age': 125,
    'email': 'validate@xiaohaijoe.com'
}
if (!validate.check(data)) {
    console.log(validate.getError())
}
```




