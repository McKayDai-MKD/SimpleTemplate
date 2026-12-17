# SimpleTemplate

用 ANTLR4 写的极简字符串模板引擎：变量替换、循环、条件判断，三个功能。

A minimal string template engine written with ANTLR4 in C#: variable substitution, a `repeat` loop and an `if / else` block.

## 模板语法

| 写法 | 含义 |
|---|---|
| `@{name}` | 输出变量 `name` 的值 |
| `@{user.Name}` | 输出对象属性 |
| `@{repeat 5} … @{end repeat}` | 把中间的内容重复 5 次；次数也可以是变量 |
| `@{if a > b} … @{else} … @{/if}` | 条件判断，`else` 可以省略 |

条件支持 `=`、`>`、`>=`、`<`、`<=`，两边可以是数字、变量或对象属性。

## 用法

```csharp
string template = "your name: @{user.Name}\n@{repeat count}\ntesting\n@{end repeat}";

var ctx = new Dictionary<string, object>();
ctx["user"] = new User { Name = "McKay" };
ctx["count"] = 2;

string result = STParser.GenerateStringView(template, ctx);
```

入口是 `SimpleTemplate/STParser.cs`：解析模板，解析出错时抛异常，否则交给 `SimpleTemplateVisitor` 渲染成字符串。

## 怎么跑

用 Visual Studio 打开 `Code/SimpleTemplate.sln`，还原 NuGet 包（Antlr4 4.5-alpha002），把 `ConsoleApplication1` 设为启动项目运行，控制台会输出一段完整示例的渲染结果。语法文件在 `Code/SimpleTemplate/g4/Template.g4`。

## 注意

- 条件只能是单个比较，不支持 `and`、`or`，也不支持算术运算。
- 变量路径最多两级（`a` 或 `a.b`）。
- 模板正文里能出现的字符在语法里是逐个列出来的，遇到没列出的字符会解析失败。
> **状态**：个人早期项目，已停止维护，代码原样保留，仅供参考。
> **许可证**：仓库未声明许可证（默认保留所有权利），如需使用请先联系作者。
