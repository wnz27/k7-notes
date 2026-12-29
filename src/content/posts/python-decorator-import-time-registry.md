---
title: "Python 装饰器何时执行：一个注册表例子就懂了"
published: 2026-12-29
description: "用一个可运行的格式导出注册表，分清 Python 装饰器的执行时机、模块导入时的注册行为，以及自动注册的适用边界。"
tags: ["Python", "装饰器", "开发实践"]
category: "编程语言"
draft: false
---

> 时间说明：本文改自我在 2020 年阅读《流畅的 Python》时整理的第 7 章笔记。格式导出示例为本文重新编写，并在 Python 3.9.6 下验证。

刚学 Python 装饰器时，我能照着例子写出 `@decorator`，却容易混淆两个时刻：函数被定义时发生了什么，函数被调用时又发生了什么。

这个区别在注册装饰器里很直观。假设程序支持多种数据导出格式，每增加一种格式，都要让调用方找得到对应函数。一个小注册表既能完成这件事，也能把装饰器的执行顺序展示出来。

## 一、先运行一个注册表

把下面的代码保存为 `exporters.py`：

```python
registry = {}


def register(func):
    print(f"register: {func.__name__}")
    registry[func.__name__] = func
    return func


@register
def csv(rows):
    print("call: csv")
    return "\n".join(",".join(row) for row in rows)


@register
def markdown(rows):
    print("call: markdown")
    return "\n".join("| " + " | ".join(row) + " |" for row in rows)


def main():
    print("call: main")
    print("registered:", sorted(registry))
    rows = [["name", "score"], ["climbing", "90"]]
    for name in ("csv", "markdown"):
        print(registry[name](rows))


if __name__ == "__main__":
    main()
```

执行 `python3 exporters.py`，输出如下：

```text
register: csv
register: markdown
call: main
registered: ['csv', 'markdown']
call: csv
name,score
climbing,90
call: markdown
| name | score |
| climbing | 90 |
```

两条 `register` 最先出现，此时 `main()` 还没有运行，`csv()` 和 `markdown()` 的函数体也没有执行。模块加载完成后，注册表里已经有两个函数，`main()` 只需按名称取出并调用。

## 二、导入和调用要分开看

在同一个目录只导入模块：

```bash
python3 -c 'import exporters; print(sorted(exporters.registry))'
```

输出只有：

```text
register: csv
register: markdown
['csv', 'markdown']
```

`main()` 受 `if __name__ == "__main__"` 保护，导入时不会运行。两个导出函数虽然已经完成注册，但没有人调用，所以也没有 `call: csv` 和 `call: markdown`。

装饰器写法大致等价于：

```python
def csv(rows):
    return "\n".join(",".join(row) for row in rows)


csv = register(csv)
```

Python 先创建函数对象，再把它传给 `register`。这里的 `register` 将函数放进字典，随后原样返回，因此 `csv` 仍指向原来的函数。其他装饰器也可以返回一个包装函数，此时变量名会绑定到包装后的返回值。

更准确地说，装饰器在函数定义执行时运行。模块顶层的函数定义通常发生在导入期间；如果 `def` 位于另一个函数体内，则要等外层函数执行到这条定义，装饰器才会运行。无论装饰器何时运行，`def` 本身都不会执行函数体；只有调用对应函数时，函数体才执行。

## 三、注册装饰器省掉了重复登记

不用装饰器时，也可以手工维护同一份注册表：

```python
registry = {
    "csv": csv,
    "markdown": markdown,
}
```

新增一种格式需要完成两处修改：先定义函数，再把名称和函数加进字典。只完成前一步，程序通常不会报错，调用方却找不到新格式。这类遗漏要靠额外测试或人工检查发现。

使用 `@register` 后，函数定义处同时说明了它的用途，注册动作也跟着定义一起完成。新增格式时，只要给新函数加上同一个装饰器，调用方就可以继续通过 `registry[name](rows)` 使用它。

这个例子里的装饰器没有修改函数行为，只保存函数引用。路由注册、命令注册和策略选择也常采用类似做法，把可用功能集中放到一张表里。

## 四、实际使用时还要检查什么

**相关模块必须先导入**，装饰器不会扫描目录，也不会发现从未加载的文件。如果导出函数分散在多个模块中，启动代码需要明确导入这些模块，注册表才能收集完整。排查「为什么少了一种格式」时，可以先检查对应模块是否执行过导入。

**注册过程适合保持轻量**，保存函数引用通常很快，也容易预测结果。如果在装饰器里连接数据库、请求网络或读取大量文件，普通的模块导入就会附带这些操作，调用方很难从 `import` 语句看出成本。较重的初始化可以放到独立的启动函数里，在应用准备好后显式执行。

教学示例用函数名作为字典键，重名时后注册的函数会覆盖先注册的函数。实际项目可以在 `register` 中拒绝重复名称，让冲突在启动时暴露。

遇到装饰器相关的疑问，可以在装饰器和被装饰函数入口各加一条日志，再分别做一次「只导入」和「导入后调用」。两条时间线分清后，注册表为空、函数没有执行、导入附带额外操作等问题就容易定位了。

---

素材来自《流畅的 Python》中关于装饰器执行时机和注册装饰器的讲解，示例与说明按本文场景重写。装饰器语义参照 [Python 官方文档的函数定义部分](https://docs.python.org/3/reference/compound_stmts.html#function-definitions)。
