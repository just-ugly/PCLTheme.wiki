# PCLTheme - 基本操作

## 概述

PCLTheme 是一个轻量的主题/控件库，位于包根 `PCLTheme` 下，控件集合在 `PCLTheme/Controls` 子包中。这个文档快速说明制作 xaml 文件的步骤

## 安装

从 PyPI 安装

```powershell
pip install PCLTheme
```

## 导入

您可以直接导入PCLTheme（推荐）

```python
import PCLTheme as pt
```

或者从PCLTheme中导入部分控件

```python
from PCLTheme.Controls import text_block, my_card
```

## 第一个主页

示例代码：

```python
import PCLTheme as pt

if __name__ == "__main__":
    path = "D:\-shot 2.9.2\PCL" # 替换为 PCL 主页路径
    file_name = "Custom.xaml" # 本地自定义主页文件名

    with pt.my_card(
        title="PCLTheme",
        can_swap=False
    ):
        with pt.stack_panel():
            pt.text_block(
                margin=[0, 0, 0, 30],
                text="PCLTheme",
                font_size=36,
                font_weight="Bold",
                foreground="T2",
                background="T6",
                horizontal_alignment="Center", )

            pt.text_block(
                margin=[0, 0, 0, 30],
                text="一个用 Python 构建 PCL（个人启动页/主页）XAML 模板的轻量库&#xA;目标是让用户无需编写 XAML，就能通过 Python 语法快速构建并输出 PCL 自定义主页（Custom.xaml）",
                text_wrapping="Wrap",
                font_size=16,
                horizontal_alignment="Left",
            )

            pt.text_block(
                margin=[0, 0, 0, 10],
                text="该库亦可用于自动化批量生成 PCL 主页，实现一些高级功能",
                text_wrapping="Wrap",
                font_size=16,
                horizontal_alignment="Left",
            )

            pt.my_button(
                text="前往GitHub主页",
                color_type="Highlight",
                event_type="打开网页",
                event_data1="https://github.com/just-ugly/PCLTheme",
                height=35,
            )

    print(pt.build(path, file_name))

```

### 解释

#### 1. path 和 file_name 变量

为方便调试，该库支持使用`build(path, file_name)`将生成的代码保存在指定位置

其中`path`为 xaml 文件所在文件夹，一般该文件夹名字为`PCL`

> 日志文件也存在于这里

`file_name`为 xaml 名字，若为本地自定义主页则必须填写`Custom.xaml`。否则PCL无法识别

#### 2. text_block() 控件

以 `text_block()`为例，所有非嵌套控件都可以直接使用，括号内部的参数在相应方法文档里有细致描述

其中大部分参数都有默认值

```python
pt.text_block("最简单的一个TextBlock控件")
```

#### 3. my_card() 控件

以 `my_card()` 为例，所有嵌套控件（内部包含其他控件）的实现都需要使用 `with` 语法，在 `with` 内部的控件创建都会被渲染到 `MyCard` 控件内部

所有嵌套控件：

- Grid (`grid()`)
- MyCard (`my_card()`)
- StackPanel (`stack_panel()`)
- WarpPanel (`warp_panel()`)

#### 4. build()

使用`build()`将目前创建的所有控件渲染为xaml形式，指定路径和文件名参数还可以保存，返回值为xaml的字符串形式

> [!IMPORTANT]
>
> 每次执行`build()`后会删除所有创建的控件，即：连续build时第二次build没有任何结果
