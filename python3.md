---
title: 流畅的python2——第三章
date: 2026-11-04 23:31:09
tags: [note, python,book] 
categories:
  - note
  - 流畅的python2
---



###  Python 就是“语法糖里的字典”

看页面最上方的引言，作者（Lalo Martins）说了一句非常极端的话：**“没有 Python 程序不使用字典……Python 就是包裹在一堆语法糖中的字典。”**

*   这句话并不是夸张。在 Python 底层，类属性（`self.name`）、模块的命名空间、函数的参数（`**kwargs`），甚至调用的所有内置函数（存储在 `__builtins__.__dict__` 里），全都是用字典来维护的
*   **实践**：
    *   `model = nn.Linear(10, 20)` 时，PyTorch 底层会把这些层注册在一个 `OrderedDict` 里。
    *    `torch.save(model.state_dict(), 'model.pth')` 时，`state_dict` 就是一个巨大的字典，里面存着键值对：`{'layer1.weight': tensor(...), 'layer1.bias': tensor(...)}`。
    *   在加载 Hugging Face 的预训练模型时，读入的 `config.json` 就是一个典型的字典。

---

### 字典和集合的“引擎”——哈希表

作者提到：“由于字典的关键作用，Python 对字典做了高度优化……**Python 字典能如此高效，要归功于哈希表（Hash Table）**。”

*   **底层**：
    *   字典是通过计算“哈希值”来直接定位内存地址的。就像查字典一样，不用从头翻到尾，直接看侧边的字母索引，一下就能翻到那一页。
*   **关于集合（Set）**：
    *   文字说：“`set` 和 `frozenset` 也基于哈希表。”这意味着集合去重和查找也极快。
    *   文字还提到集合实现了**“集合论中的所有基本运算，包括并集、交集、子集测试等”**。

---

### 本章学习路线图

作者列出了本章要讲的内容

1.  **构建及处理 dict 和映射的现代句法（包括增强的拆包和模式匹配）**：
    *   *翻译*：怎么用 `**` 合并多个字典？怎么用前面学的 `match/case` 去处理复杂的字典结构？这在处理 API 返回的复杂 JSON 数据时极其好用。
2.  **映射类型的常用方法**：
    *   *翻译*：`keys()`, `values()`, `items()`，这些是遍历模型配置的必备工具。
3.  **特别处理缺失键的情况**：
    *   *翻译*：当你写 `dict['key']` 时，如果 `key` 不存在，程序直接崩溃。本章会教你用 `defaultdict` 或者 `dict.get()` 解决。
4.  **标准库中的 dict 变体**：
    *   *翻译*：比如 `OrderedDict`（有序字典）、`ChainMap`、`Counter`（用来数词频）。
5.  **set 和 frozenset 类型**：
    *   *翻译*：一个可变，一个不可变（可以作为字典的键）。
6.  **哈希表对集合和字典行为的影响**：
    *   *翻译*：为什么列表（`list`）不能当作字典的键？为什么字典的键必须是“可哈希”的？这牵扯内存不变性。


---

### 3.1 本章新增内容（字典的“进化史”）


1.  **合并字典的神器（`|` 和 `|=`）**：
    *   “包括自 Python 3.9 开始受 dict 支持的 `|` 和 `|=` 运算符。”
    *   **解读**：以前合并两个字典超级麻烦，要么用 `update()` 破坏原字典，要么写 `{**dict1, **dict2}`。现在有了 `|`，你可以直接写 `merged = dict1 | dict2`，就像数学里的求并集一样。
2.  **`dict` 彻底取代了 `OrderedDict`**：
    *   “自 Python 3.6 起，dict 也能保留键的插入顺序。”
    *   **解读**：以前 Python 的字典是乱序的，要想记住插入顺序，必须用 `collections.OrderedDict`。但从 3.6 开始，官方原生字典在底层直接加上了顺序保证。所以在现代 AI 代码中，基本可以直接用原生 `dict`，不用特意去引 `OrderedDict` 了。
3.  **视图对象（View Objects）**：
    *   “讲解 `dict.keys`、`dict.items` 和 `dict.values` 返回的视图对象。”
    *   写 `model.state_dict().keys()` 时，拿到的不是一个大列表，而是一个“视图”。它的好处是**极省内存**，它就像一个窗户，你看着字典里的数据，但并没有把数据复制一份出来。
4.  **底层优化**：
    *   “节省了内存，还能保留键的插入顺序。”
    *   说明 Python 核心开发者为了更省内存，把哈希表的底层数据结构重写了，挤掉了以前浪费的空隙。

---

### 3.2.1 字典推导式

第二章学了**列表推导式**（`[...]`），现在可以无缝衔接**字典推导式**（`{key: value ...}`）。



### 示例 3-1 逐行精讲（高阶代码逻辑）

这个示例演示了如何对一个国际电话区号列表进行反复的变形。

#### 1. 原始数据（注释 ❶）
```python
dial_codes = [
    (880, 'Bangladesh'),
    (55, 'Brazil'),
    (86, 'China'),
    # ... 省略
]
```
*   这是一个包含**元组**的列表。每个元组的结构是 `(区号, 国家名)`。

#### 2. 翻转键值对（注释 ❷）
```python
country_dial = {country: code for code, country in dial_codes}
```
*   **解读**：看等号右边 `for code, country in dial_codes`，这里巧妙利用了**解包**。然后，推导式用 `country` 作键，`code` 作值。
*   结果直接从 `[ (880, '孟加拉国'), ... ]` 变成了 `{'孟加拉国': 880, ...}`。

#### 3. 过滤、转换与大写（注释 ❸，全页最复杂代码）
```python
{code: country.upper()
 for country, code in sorted(country_dial.items())
 if code < 70}
```
*   **拆解**：
    1.  `country_dial.items()`：把字典变成一个个的 `(国家名, 区号)` 键值对。
    2.  `sorted(...)`：**注意，它默认按照国家名字母顺序排序**（B, I, R, U...）。
    3.  `for country, code in ...`：遍历排序后的结果。
    4.  `if code < 70`：**卫语句过滤**。只保留区号小于 70 的国家。
    5.  `code: country.upper()`：又翻转了一次，用区号作键，把国家名变成大写作为值。
*   **最终结果**：
    `{55: 'BRAZIL', 62: 'INDONESIA', 7: 'RUSSIA', 1: 'UNITED STATES'}`。

---

### 实战

深度学习**构建词表（Vocabulary）**。

在 NLP（自然语言处理）中，模型只认识数字。需要把人类语言（字符串）映射到数字 ID 上，字典推导式就是干这个的：

```python
# 假设你有一堆文本，已经分好词了
words = ["I", "love", "deep", "learning", "and", "I", "love", "AI"]

# 1. 用集合（set）去重，并统计词频，然后构建 词 -> ID 的字典
# 这里的 {word: idx for idx, word in enumerate(...)} 就是典型的字典推导式
vocab = {word: idx for idx, word in enumerate(sorted(set(words)))}
# 结果: {'AI': 0, 'I': 1, 'and': 2, 'deep': 3, 'learning': 4, 'love': 5}

# 2. 有了词表，你就可以把句子变成张量了
input_ids = [vocab[w] for w in words] 
# 结果: [1, 5, 3, 4, 2, 1, 5, 0]
```

**总结：**
1.  现代 Python 字典（3.6+）自带顺序，无需再用 `OrderedDict`。
2.  合并字典直接用 `|`（Union）。
3.  字典推导式 `{k: v for ...}` 是数据清洗和特征映射的绝对主力。





### 顶部注释

*   **注释 ❶、❷、❸**：是对上一页字典推导式那行长代码的逐段翻译：
    *   提取键值对 -> 按国家名称排序 -> 过滤出区号小于 70 的 -> 将国家名转为大写。
    *   **咩咩咩**：其实不用死记硬背，这种复杂的推导式，你只要记住**“看到括号里第一个冒号，左边就是 Key，右边就是 Value”**就行了。至于过滤条件 `if`，写在后边。

---

### 3.2.2 映射拆包（`**` ）

`*` 用于列表和元组。这里 `**` 是用来处理**字典（映射）**的。

#### 1. 函数调用时的 `**`
```python
>>> def dump(**kwargs):
...     return kwargs
```
*   **解读**：`**kwargs` 是 Python 里的“字典收集器”。传进去 `dump(a=1, b=2)`，函数内部就会自动把它们组装成字典 `{'a': 1, 'b': 2}`。
*   **DL 实战**： `nn.Linear(**config)`。 `config` 是一个字典（比如 `{'in_features': 10, 'out_features': 20}`），前面的 `**` 会把它**解开**，变成关键字参数传给函数，。注意书里说的“键必须是字符串”，因为函数参数名不能是数字。

#### 2. 字典字面量中的 `**`（合并字典）
```python
>>> {'x': 1, **{'y': 2, 'z': 3}}
{'x': 1, 'y': 2, 'z': 3}
```
*   其实这就是我们在第 29 页学的，用 `**` 把一个字典拆开，塞进另一个新字典里。

#### 3. 键冲突的法则
```python
>>> {'a': 0, **{'x': 1}, 'y': 2, **{'z': 3, 'x': 4}}
{'a': 0, 'x': 4, 'y': 2, 'z': 3}
```
*   原字典里的 `x=1` 和后面拆包进来的 `x=4`。最终结果是 `4`。
*   **规定喵**：在字典拆包合并时，如果遇到重复的键，**后面的值会覆盖前面的值**。
---

### 3.2.3 使用 `|` 合并映射（Python 3.9）

在 Python 3.9 之前，合并字典要么用 `.update()`（破坏原字典），要么用 `{**d1, **d2}`。现在有了 `|`，一切都结束了。

#### 1. `|` 运算符（并集）
```python
>>> d1 = {'a': 1, 'b': 3}
>>> d2 = {'a': 2, 'b': 4, 'c': 6}
>>> d1 | d2
{'a': 2, 'b': 4, 'c': 6}
```
*   **解读**：`|` 和 `{**d1, **d2}` 的效果一模一样。遇到相同的键 `a` 和 `b`，`d2` 的值覆盖了 `d1` 的值，并且生成了一个**全新的字典**。`d1` 和 `d2` 本身没变。

#### 2. `|=` 运算符（就地更新）
```python
>>> d1 |= d2
>>> d1
{'a': 2, 'b': 4, 'c': 6}
```
*   **解读**：这就像我们之前学的 `+=`。`|=` 是**原地修改**。它把 `d2` 的内容合并进 `d1` 里，`d1` 的变量地址没变，只是内容增加了。如果你要频繁把一个庞大的字典合并进主字典，用 `|=` 更省内存（不用每次新建对象）。

#### 3. “废话”（略读）
最后一段文字说：“新映射的类型与左操作数相同。这背后涉及运算符重载规则，详见第 16 章。”
*   大白话：用 `d1 | d2`，如果 `d1` 是个普通的 `dict`，那结果就是个普通的 `dict`。如果你在左边用了自定义的字典子类，结果还是那个子类。这里不用深究。

---

### 配置字典合并

在训练模型时，往往有**默认配置**和**实验配置**。

```python
default_config = {'lr': 0.01, 'batch_size': 32, 'optimizer': 'Adam'}
experiment_config = {'lr': 0.001, 'epochs': 10}

# 用 | 合并：实验配置覆盖了默认的 lr，并加上了 epochs
final_config = default_config | experiment_config 
# 结果: {'lr': 0.001, 'batch_size': 32, 'optimizer': 'Adam', 'epochs': 10}
```


**总结：**
1.  `**` 用于函数传参（拆解字典）和构造字典（合并）。
2.  `|` 用于合并两个字典生成新字典（`|=` 是原地合并）。
3.  **覆盖原则**：合并时，右边的值干翻左边的值。
解：

---

### 左侧边注（略读，了解即可）

*   **内容**：“如果你需要维护使用 Python 3.8 或更早版本编写的代码，请看‘PEP 584...’”
*   **解读**：这就是个历史遗留提示。上一页我们学了用 `|` 合并字典（3.9 引入），如果你维护老代码（3.8 及以前），就用 `{**d1, **d2}` 的写法。

---

### 3.3 使用模式匹配处理映射

我们用 `match/case` 匹配了**序列**（列表/元组）。现在，我们要用它来匹配**映射**（字典）。

#### 1. 映射模式
*   **原文**：“映射的模式看似 dict 字面量，其实能够匹配 `collections.abc.Mapping` 的任何具体子类或虚拟子类。”
*   **白话**：在 `case` 里面写 `{'type': 'book'}`，它代表的不是“这个字典必须和我长得一模一样”。它的真实含义是：**“不管这个大字典里装了多少乱七八糟的键，只要它包含了 `type` 这个键，并且值是 `'book'`，就算匹配成功”**。
*   **核心差异**：**匹配序列（列表）要求长度严格一致，但匹配映射（字典）是“子集匹配”！** 在 `case` 里没写的键，都会被自动忽略。

#### 2. 它的应用场景
*   文字特意提到：JSON API、MongoDB、PostgreSQL 等。
*   **DL 实战**：调用 OpenAI 的 API，返回的数据是一个巨大的嵌套字典。里面有 `choices`，有 `usage`，有 `id`。只需要提取 `role` 和 `content`。这时候用 `match/case` 匹配字典结构。

---

### 示例 3-2 代码逐行精讲（数据清洗）

这段代码演示了如何处理“半结构化数据”（就是格式不太统一的数据）。

```python
def get_creators(record: dict) -> list:
    match record:
        # ❶ 匹配带有 'type': 'book', 'api': 2，且包含 'authors' 列表的情况
        case {'type': 'book', 'api': 2, 'authors': [names]}: 
            return names

        # ❷ 匹配带有 'type': 'book', 'api': 1，且包含 'author' 单人的情况
        case {'type': 'book', 'api': 1, 'author': name}:
            return [name]

        # ❸ 只要是 'book'，但缺少版本号或作者，报错
        case {'type': 'book'}:
            raise ValueError(f"Invalid 'book' record: {record!r}")

        # ❹ 匹配电影，并提取导演
        case {'type': 'movie', 'director': name}:
            return [name]

        # ❺ 啥都不匹配就报错
        case _:
            raise ValueError(f"Invalid record: {record!r}")
```

*   **注释 ❶ 深度解析**：`case {'type': 'book', 'api': 2, 'authors': [names]}:`
    *   这里把**字典匹配**和**序列匹配**套娃了
    *   它要求这个字典里，`authors` 这个键对应的值，**必须是一个列表**，并且列表里只有一个元素，把它解包给 `names`。
*   **注释 ❸ 的细节**：
    *   如果传进来的字典是 `{'type': 'book', 'title': 'Python'}`，它匹配不到 ❶ 和 ❷（因为没有 api 和 author）。
    *   但是它会匹配到 ❸！因为它包含了 `'type': 'book'`。由于没写其他键，其他的都会被忽略。
*   **注 1 提到**：这里的 `dict` 只是个类型注解，实际上它不挑，只要长得像字典就行。

---

### 底部文字（注意事项）

这里总结了几个重要的规则：

1.  **子集匹配原则**：“匹配含有 'type': 'book'，而且 'authors' 键映射一个序列的映射对象。”
    *   大白话：字典匹配就是找子集，字典可以很大，但只要包含了需要的键值对，就算成功。
2.  **空字典 `{}` **：
    *   虽然书上没明说，必须知道：在 `match/case` 里，如果写 `case {}:`，它会匹配**任何字典**！因为它不要求包含任何特定键。这通常用来做 `case _:` 的变体，**只捕获字典**。
3.  **返回类型**：“以列表形式返回名字”。
    *   仔细看代码，不管匹配到哪种情况，函数最终都返回一个列表（`[names]` 或 `[name]`）。这保证了函数接口的一致性。

---

### 清理不规范的模型配置

假设你写了一个框架，用户传进来的 `config` 字典五花八门，有的是老版本，有的是新版本：

```python
config1 = {'optimizer': 'Adam', 'lr': 0.001, 'betas': (0.9, 0.999)}
config2 = {'optimizer': 'SGD', 'lr': 0.01, 'momentum': 0.9}
config3 = {'loss': 'MSE'} # 缺东西

match config:
    # 直接匹配并提取 Adam 的超参数，多余的键（如 loss 等）自动忽略
    case {'optimizer': 'Adam', 'lr': float(lr), 'betas': (float(b1), float(b2))}:
        print(f"初始化 Adam, lr={lr}, betas={b1, b2}")
        
    case {'optimizer': 'SGD', 'lr': float(lr), 'momentum': float(m)}:
        print(f"初始化 SGD, lr={lr}, momentum={m}")
        
    case _:
        raise ValueError("配置不完整或格式不对！")
```
用 `match/case` 做配置校验和提取，不然就写一堆 `if 'optimizer' in config and config['optimizer'] == 'Adam'` 

**总结：**
1.  `match/case` 处理字典，只看写出来的键，没写的自动忽略。
2.  字典模式可以嵌套序列模式（如 `[names]`），校验极其严密。
3.  不仅能匹配内置的 `dict`，还能匹配任何实现了字典协议的类。


---

### 第一板块：右上方代码验证证明理论

这段代码是验证上一页 `get_creators` 函数的具体表现（注：原书代码用 `dict()` 和 `OrderedDict` 构造字典，是为了证明 `match` 对任何字典子类都通用）。

#### 1. 验证普通字典与“子集匹配”
```python
>>> b1 = dict(api=1, author='Douglas Hofstadter', type='book', title='Gödel, Escher, Bach')
>>> get_creators(b1)
['Douglas Hofstadter']
```
*   **解读**：这个字典里**没有** `authors` 键，也没有 `api: 2`。但它包含了 `'type': 'book'`、`'api': 1` 和 `'author'`，多余的 `title` 键直接被忽略了。

#### 2. 验证 OrderedDict 与“顺序无关”
```python
>>> b2 = OrderedDict(api=2, type='book', title='Python in a Nutshell', authors='Martelli Ravenscroft Holden'.split())
>>> get_creators(b2)
['Martelli', 'Ravenscroft', 'Holden']
```
*   **解读**：这个字典的顺序很乱（`api` 在最前面，`type` 在第二），但依然匹配了，这证明了**模式匹配只看键存不存在，不看键在哪个位置**。

#### 3. 验证非字典类型
```python
>>> get_creators('Spam, spam, spam')
ValueError: Invalid record: 'Spam, spam, spam'
```
*   传个字符串进去，连结构都不对，直接掉落到底部的 `case _:` 兜底分支，抛出异常。

---

### 中间文字与下方代码（`**details`）



作者：“注意，模式中键的顺序无关紧要... 也没有必要使用 `**extra` 匹配多出的键值对，倘若你想把多出的键值对捕获到一个 dict 中，可以在变量前面加上 `**`...”

看下方的示例代码：
```python
>>> food = dict(category='ice cream', flavor='vanilla', cost=199)
>>> match food:
...     case {'category': 'ice cream', **details}:
...         print(f'Ice cream details: {details}')
...
Ice cream details: {'flavor': 'vanilla', 'cost': 199}
```
*   看看这个 `**details`，它就是我们之前学的 `*rest`（捕获剩余列表项）的**字典版本**。
*   它的意思是：“只要这个字典里有 `category` 且值为 `'ice cream'`，剩下的所有键值对，不管是什么，统统打包进一个新的字典 `details` 里！”
*   **实践**：在加载模型配置，只想强制校验模型的类型是 Transformer，其他的超参数都不关心，只想原封不动地传给模型初始化函数：
    ```python
    config = {'model_type': 'Transformer', 'lr': 0.001, 'batch_size': 32, 'dropout': 0.1}
    
    match config:
        case {'model_type': 'Transformer', **kwargs}:
            # 在这里，kwargs 自动收集了 lr, batch_size, dropout 等所有剩下的参数
            model = build_transformer(**kwargs) 
    ```
    一行代码，既做了类型校验，又完成了参数提取，简直完美。

---

###  `match` 与 `defaultdict`）


> “模式匹配不自动处理缺失的键，因为模式匹配始终使用 `d.get(key, sentinel)` 查找... 仅当匹配对象在运行 match 语句之前已经含有所需的键才能成功。这是与 3.5 节讲解的 defaultdict 的巨大区别。”

*   **解读**：
    *   如果你匹配 `case {'type': 'book', 'author': name}:`，而字典里没 `author` 这个键，`match` 会**直接匹配失败**，去试下一个 case。
    *   而我们在后面要学的 `defaultdict`（默认字典）是：你用 `d['author']` 取值时，如果没有，它会自动用默认值填进去。




---

### 3.4 映射类型的标准 API

#### 1. 为什么要用抽象基类？
文字说：“`collections.abc` 模块中的抽象基类 `Mapping` 和 `MutableMapping`... 主要作用是确立映射对象的标准接口，并在需要广义映射对象时作为 `isinstance` 测试标准。”

*   **翻译**：在 Python 里，字典（`dict`）是“事实标准”。但除了 `dict`，还有很多其他类型的字典（比如第三方库自己写的、或者后面的 `defaultdict`）。
*   如果你想写一个通用函数，判断“**你传进来的这个对象，到底是不是一个字典（或者像字典）**”，千万不要写 `isinstance(x, dict)`，因为这会把其他长得像字典的类排除在外。
*   **正确写法**：`isinstance(x, abc.Mapping)`。只要这个类实现了字典该有的方法，它就算过关。这就是前面一直强调的**“鸭子类型”**。

#### 2. 实例代码（左中部分）
```python
>>> my_dict = {}
>>> isinstance(my_dict, abc.Mapping)
True
>>> isinstance(my_dict, abc.MutableMapping)
True
```
*   `dict` 既是不可变映射（`Mapping`），又是可变映射（`MutableMapping`），所以全返回 `True`。

---

### 第图 3-1 映射的“族谱图”

核心 UML 继承图

1.  **`Collection`（基础三件套）**：包含 `__contains__`（`in` 操作）、`__iter__`（`for` 循环）、`__len__`（`len()`）。
2.  **`Mapping`（不可变映射）**：
    *   继承了 `Collection`。
    *   **斜体字代表抽象方法，必须由你自己实现**：`__getitem__`、`__len__`、`__iter__`。
    *   **非斜体字代表普通方法，框架帮你写好了**：`get`、`items`、`keys`、`values`。只要把上面三个斜体字实现了，这三个方法就能直接用。
3.  **`MutableMapping`（可变映射）**：
    *   继承了 `Mapping`。
    *   **必须实现**：`__setitem__`（赋值）、`__delitem__`（删除）。
    *   **白嫖**：`pop`、`popitem`、`clear`、`update`、`setdefault`。


作者说：“**如果想自定义映射类型，扩展 `collections.UserDict` 或通过组合模式包装 `dict` 更简单**。”
如果你以后需要写一个特殊的字典（比如：每次存入数据时，自动打印一行日志；或者每次读取时，自动把数据转成 Tensor），就不需要从零开始写。你只需要继承 `MutableMapping`，实现那几个核心的斜体方法，剩下的几十个字典方法，可以直接白嫖。

---

### 3.4.1 “可哈希”指什么？

这是全书最核心的底层概念之一。

**什么是可哈希（Hashable）？**

满足两个条件：
1.  **生命周期内哈希值不变**：底层有 `__hash__()` 方法。
2.  **可与其他对象比较**：底层有 `__eq__()` 方法（判断两对象是否相等）。

**铁律**：**只有可哈希的对象才能作为字典（`dict`）的键（Key）和集合（`set`）的元素。**

#### 为什么会有这条规则？
哈希表（字典的底层）是怎么找东西的？
当 `key` 存进字典时，字典会先算一下它的哈希值（一个数字），然后根据这个数字把它塞进特定的内存格子里。等你下次来找的时候，字典再算一遍哈希值，直接去那个格子拿东西。
*   如果这个 `key` 在里面被修改了，它的哈希值就会变。当你再拿着原来的特征去找它时，就找不到了。

#### 所以，谁能当键？谁不能？
*   **能**：数字（`int`、`float`）、字符串（`str`）、元组（`tuple`，但前提是元组里的每一个元素也都必须可哈希）。
*   **不能**：列表（`list`）、字典（`dict`）、集合（`set`）。因为它们是可变对象，随时可能被“原地修改”。
*   **PyTorch 的张量（Tensor）默认是不可哈希的！** 因为张量是可变对象（你可以写 `tensor[0] = 5`）。如果你试图写 `my_dict[torch.tensor([1,2])] = 'value'`，直接报 `TypeError: unhashable type: 'Tensor'`。

#### 底部脚注 2（强迫症作者的吐槽）
*   作者说：我喜欢用“哈希码”这个词，而不是“哈希值”。有些不懂装懂的人会说“哈希值容易被混淆”，其实只要知道它是用来做键的就行了。这段是翻译和作者的碎碎念，略过即可。

---

### 实战：模型输出与字典键

**场景：处理 Hugging Face 的 Tokenizer**
在 NLP 里，我们要把词变成数字，字典是 `{'apple': 1, 'banana': 2}`。因为 `'apple'` 是字符串（不可变，可哈希），所以它能完美作为键。

**场景：数据增强的配置**
假设你写了一个数据增强的工厂函数，你想把不同的参数组合缓存起来。
```python
# 正确做法：用元组（不可变且元素可哈希）作为字典的键
transform_cache = {}
config_key = (224, 224, 'RandomCrop', True) 
transform_cache[config_key] = build_transform(...) 

# 错误做法：用列表
# config_key = [224, 224, 'RandomCrop', True] # 报错 unhashable type: 'list'
```

**总结：**
1.  遇到判断“是不是字典”的需求，请用 `isinstance(x, abc.Mapping)`。
2.  继承了 `MutableMapping`，只需要写几个底层方法，就能白嫖一整套字典方法。
3.  **只要你想把一个对象放进 `set` 里，或者当 `dict` 的键，它必须是不可变的（元组、字符串、数字）。**



---

### “可哈希”的判定

这段代码极其直观地演示了上一页的理论：**元组（tuple）是可哈希的，但前提是里面的“所有元素”都必须可哈希。**

#### 1. 成功案例（tt）
```python
>>> tt = (1, 2, (30, 40))
>>> hash(tt)
-41184992344501110  # 成功算出一个哈希值
```
*   **解读**：`tt` 是个元组，里面装了两个数字和一个内部元组 `(30, 40)`。因为数字和元组都是**不可变**的，所以整体 `tt` 是可哈希的。

#### 2. 失败案例（tl）—— 经典的报错
```python
>>> tl = (1, 2, [30, 40])
>>> hash(tl)
TypeError: unhashable type: 'list'
```
*   **解读**：`tl` 也是个元组，但里面装了一个**列表** `[30, 40]`。因为列表是可以随时修改的（`append`，`pop` 等），一旦修改，它的哈希值就会变，字典的底层索引就会崩溃。因此，Python 直接拒绝为包含列表的元组计算哈希值。
*   这就解释了为什么我们在第一章造的扑克牌 `Card` 类如果要做字典的键，里面不能存列表。

#### 3. 补救案例（tf）
```python
>>> tf = (1, 2, frozenset([30, 40]))
>>> hash(tf)
-41184992344501110 # 又成功了！
```
*   **解读**：如果非要在元组里套一个“集合”，那就必须用 `frozenset`（冻结的集合）。它跟普通集合的区别就是**不可变**，所以它是可哈希的。

#### 4. 关于自定义类的底层规定
右侧文字提到：“用户定义的类型默认是可哈希的... 如果自己实现了 `__eq__()`，就必须实现 `__hash__()`。”
*   **翻译**：在 Python 里，如果你写了一个类，默认你比较两个对象是否相等，比的是**内存地址**（`id()`）。如果你的两个对象内容完全一样，但地址不同，它们是不相等的。
*   如果你重写了 `__eq__`（改成判断内容是否一样），那么你必须重写 `__hash__`（让内容相同的对象拥有相同的哈希值）。否则，字典就找不到东西了。

---

### 表 3-1 映射类型的方法对比

左下角的表，列了 `dict`、`defaultdict`、`OrderedDict` 的常用方法。

1.  `defaultdict` 的特权：`d.default_factory`。
    *   这是它的核心，下一节马上讲。意思是“如果找不到键，就用这个工厂函数造一个默认值出来”。
2.  **`OrderedDict` 的历史**：虽然现在原生 `dict` 已经有序了，但在 Python 3.6 之前，如果你要保证字典的顺序，必须用 `OrderedDict`。
3.  **通用的操作**：`d.clear()`（清空）、`d.copy()`（浅拷贝）、`del d[k]`（删除）。

---

### 3.4.2 映射方法概述

“表 3-1 列出了 dict、collections.defaultdict 和 collections.OrderedDict 实现的方法... 接下来概览 Python 中最常用的映射类型的 API。”

*   `d.update()`：用另一个字典更新自己。
*   `d.setdefault()`：处理缺失的键。
*   **`collections.defaultdict` 和 `collections.Counter`**：这两个 NLP 处理中常用。

---

###  实战：为什么 Tensor 不能当字典的键？



```python
# 错误代码
my_dict = {}
tensor_key = torch.tensor([1, 2, 3])
my_dict[tensor_key] = "value" 
# 报错！TypeError: unhashable type: 'Tensor'
```
*   Tensor 是**可变**的。可以写 `tensor_key[0] = 5`。
*   **怎么解决？** 如果真的想用 Tensor 的特征值作为键（比如做缓存），你需要把它变成不可变的形式，比如转成元组：`tuple(tensor.tolist())`，或者直接转成字符串 `str(tensor)`。

**总结：**
1.  **字典的键必须绝对不可变**（数字、字符串、元组，或者 `frozenset`）。
2.  **元组是套娃大师**，但它的每一个子元素也必须不可变。
3.  如果自定义类要当键，`__eq__` 和 `__hash__` 必须配套出现。



---

### 三剑客

#### 1. `d.get(k, [default])`
*   **解读**：直接写 `d[k]` 如果字典里没有这个键，程序直接报错崩溃（`KeyError`）。但如果你用 `d.get(k)`，找不到就返回 `None`；如果你写 `d.get(k, 0)`，找不到就返回 `0`。
*   **DL 实战**：在 NLP 里查词表，遇到不认识的词（OOV问题），千万别用 `d[word]`，一定要用 `d.get(word, unk_id)`，把生词统一定向到 `<UNK>` 标记。

#### 2. `d.items()` / `d.keys()` / `d.values()`
*   **解读**：获取字典的键、值、键值对。表格里特别写了，它们返回的是**视图对象**。意思是它们只占极小内存，不复制数据，改动原字典，视图立刻跟着变。
*   **DL 实战**：在遍历模型所有层的时候经常写：`for name, param in model.named_parameters():`，这就类似于字典的 `items()`。

#### 3. `d.pop(k, [default])`
*   **解读**：弹出并删除指定的键。常用于你需要“消费”掉某个配置项，用完就删，防止重复使用。

---

### 处理“缺失键”

#### 1. `d.setdefault(k, [default])`
*   **白话**：如果字典里有 `k`，直接返回对应的值。如果**没有** `k`，它就把 `k` 加进去，值设为 `default`，然后再把 `default` 返回给你。
*   **DL 实战（数据分组）**：假设有 1000 条图片数据，要按类别（猫、狗、鸟）分组：
    ```python
    groups = {}
    for img, label in dataset:
        # 如果 label 第一次出现，创建一个空列表；如果存在，直接取出来。
        groups.setdefault(label, []).append(img) 
    ```
    一行代码顶替了 `if label not in groups:` 的判断。

#### 2. `d.__missing__(k)` 与 表下方的 `defaultdict`
*   **解读**：当你不小心写 `d[k]` 找不到键时，Python 底层会调用 `__missing__`。但原生 `dict` 没实现这个方法，所以报错。而下一节要讲的 `defaultdict`（表下方的脚注 a），就是重写了这个魔法方法，当你找不到键时，自动生成一个默认值。

---

### 现代语法与派生类专属

#### 1. `d | other` 和 `d |= other`
*   **解读**：这就是我们上一节刚学过的合并字典的运算符（Python 3.9 引入）。

#### 2. `d.__reversed__()`
*   **解读**：用来倒序遍历字典。因为从 Python 3.6 开始字典自带顺序，所以现在可以直接 `reversed(d)` 了。

#### 3. `OrderedDict` （看中间列）
*   **`d.move_to_end(k, [last])`**：这是一个特殊的方法，只有 `OrderedDict`（有序字典）才有。它能把某个键移动到字典的最前面或最后面。
*   **`popitem(last=True)`**：普通字典的 `popitem` 是后进先出（LIFO）。但 `OrderedDict` 可以设置 `last=False`，实现先进先出（FIFO）弹出数据。这也是实现 LRU（最近最少使用）缓存算法的核心。

---

### `update` 的鸭子类型

**“`d.update(m)` 处理第一个参数 `m` 的方式是‘鸭子类型’的典型应用：先检查 `m` 有没有 `keys` 方法，如果有，则假定 `m` 是映射；否则，退而求其次，假定 `m` 是键值对形式。”**

*   **解析**：当你想给字典更新数据时，写 `my_dict.update(other)`。
    *   如果 `other` 是一个字典（因为它有 `keys()` 方法），Python 就按字典的方式遍历它。
    *   如果 `other` 不是字典，但它是长得像 `[('a', 1), ('b', 2)]` 这样的可迭代对象，Python 也不会报错，而是默认里面装的是一个个“键值对元组”，照样给你更新进去。
*   这种**我不在乎你是什么类型，只在乎你能干什么（有没有 `keys` 方法）**，就是 Python鸭子类型。

---

### 总结


1.  能不用 `d[k]` 取值，就尽量用 `d.get(k)`，防止程序崩溃。
2.  要给一个多分类数据集分桶时，`setdefault` 


### 3.4.3 插入或更新可变的值

如果你用 `d[k]` 去取一个不存在的键，Python 会直接抛出 `KeyError`（快速失败原则）。

为了防止程序崩溃，聪明人会用 `d.get(k, default)`（比如默认返回 `None` 或 `0`）。

**但是，如果字典的“值”是一个可变对象（比如一个列表 List），`get()` 用起来就有点恶心了。**

作者抛出了一个需求：我们要写一个脚本，分析《Python之禅》的文本，找出每个单词出现的位置。
*   **键（Key）**：单词（比如 "Beautiful"）
*   **值（Value）**：一个列表，里面装着所有出现的位置坐标 `[(行号, 列号), ...]`

---

### 示例 3-3 与 3-4 代码深度还原（展示“笨办法”）

看示例 3-3 的输出结果：
```text
beats [(11, 23)]
Beautiful [(3, 1)]
better [(3, 14), (4, 13), (5, 11), (6, 12), (7, 9), (8, 11), (17, 8), (18, 25)]
```
*   **解读**：目标很明确。单词 "better" 出现了 8 次，它的值就是一个包含 8 个坐标元组的列表。

再看示例 3-4 的代码：
作者在这里使用的是 `dict.get()`。它的代码逻辑大概是这样的：

```python
index = {}
# ... 略过读取文件的代码 ...
for match in WORD_RE.finditer(line):
    word = match.group()
    column_no = match.start() + 1
    location = (line_no, column_no)
    
    # 核心痛点：使用 get() 的三步走
    occurrences = index.get(word, []) # ① 如果没有这个词，返回空列表 []
    occurrences.append(location)      # ② 把新位置追加进去
    index[word] = occurrences         # ③ 再重新塞回字典里
```
*   **大白话**：你看注释，文字说“示例 3-4 中的脚本不太完美，目的是告诉你 `dict.get` 不是处理缺失键的最佳方式。”
*   **不够完美** 每次遇到一个词，你都要先 `get` 查一下，再 `append` 加进去，最后还要重新赋值。这写了足足三行代码，太啰嗦了。而且，如果这个词是第一次出现，你还要造一个 `[]` 出来。

---

### 底部脚注

看左下角的注 4：
> “原脚本出自 Martelli 的演讲... 他的脚本其实是演示 `dict.setdefault`，如示例 3-5 所示。”

如果把上面的核心痛点用 `setdefault` 改写，代码会变成这样：
```python
# 非常优雅的一行！
index.setdefault(word, []).append(location)
```
*   **解析**：它的意思是，去字典里找 `word`，如果找不到，就建一个空列表 `[]` 塞进去。然后，**不管找没找到，直接对返回的那个列表执行 `.append()`**。这就完美解决了“初始化”和“追加”的割裂感。

---

### 实战性能

除了搞文本索引，你在处理数据时，这种**“分组字典（Dict of Lists）”**的模式无处不在：

**场景：把图片按类别分组（数据清洗与打包）**
假设你有一堆猫、狗、鸟的图片路径，你要把它们分到不同的文件夹里：
```python
dataset = [("cat1.jpg", "cat"), ("dog1.jpg", "dog"), ("cat2.jpg", "cat")]

# 笨办法（用 get）
groups = {}
for img, label in dataset:
    lst = groups.get(label, [])
    lst.append(img)
    groups[label] = lst

# 优雅的办法（用 setdefault）
groups = {}
for img, label in dataset:
    groups.setdefault(label, []).append(img)
```

**总结：**
1.  `dict.get()` 适合用来获取单个值（比如 `count = d.get(word, 0) + 1`）。
2.  但如果字典的值是个**列表**，并且你需要往里面**不断塞东西**，这时候 `get()` 就很丑了。
3.  `setdefault()` 



### 示例 3-4 的收尾

```python
    # ❶ 获取 word 出现的位置列表，如果未找到，则返回 []
    occurrences = index.get(word, [])
    # ❷ 把新找到的位置追加到 occurrences 中
    occurrences.append(location)
    # ❸ 把更新后的 occurrences 放入 index 字典
    index[word] = occurrences 
```
*   **解读**：这段代码虽然能用，但太啰嗦了。
*   **注释 ❹ 的小提示**：看 `for word in sorted(index, key=str.upper)`。这展示了字典在迭代时，默认迭代的是**键（Keys）**。这里用 `key=str.upper` 实现了忽略大小写的字母排序。

---

### then


来看示例 3-5 中的核心（注释 ❺）：
```python
# 核心代码只有这一句：
index.setdefault(word, []).append(location)
```
*   **手把手拆解这行代码的执行逻辑**：
    1.  `index.setdefault(word, [])`：去字典 `index` 里找 `word`。
    2.  如果 `word` **不存在**：在字典里建一个 `word: []` 的键值对，并且**返回这个新创建的空列表的引用**。
    3.  如果 `word` **已经存在**：不管它的值是什么，直接**返回那个已存在的列表的引用**。
    4.  接下来，后面的 `.append(location)` 就能直接生效了，因为它拿到了列表的内存地址，可以往里面无限塞数据。


---

### 注 5

> “这里把方法当作一等对象使用... `my_dict.setdefault(key, []).append(new_value)`”
> “也就是，下面这一行（错误示范）：`my_dict.setdefault(key, []); my_dict[key].append(new_value)`”

*   **深度剖析**：
    *   上面的代码只进行了 **一次** 哈希查找（找 `key`）。
    *   如果把它拆成两行（先 setdefault 确保存在，再 `my_dict[key]` 取出列表来 append），底层会进行 **两次** 哈希查找
    *   在巨大的数据量面前，多一次哈希查找就会多消耗一点时间和 CPU 周期。

---

### 实战


**场景 1：构建 NLP 词频字典（Bag of Words）**
```python
word_counts = {}
for word in text:
    # 统计每个词出现的次数
    word_counts.setdefault(word, 0)
    word_counts[word] += 1
# (优化写法：word_counts[word] = word_counts.get(word, 0) + 1，或者用我们下面要学的 Counter)
```

**场景 2：把变长特征按类别归组**
假设你在做图神经网络（GNN）或目标检测，要把不同的锚框（anchor）按类别（比如不同大小的目标）分组：
```python
anchors_by_size = {}
for box, size_category in boxes:
    # 一行代码把框塞进对应的尺寸分类列表中
    anchors_by_size.setdefault(size_category, []).append(box)
```

**场景 3：用 `defaultdict` 彻底取代它（下一页预告）**
虽然 `setdefault` 很爽，但每次都要写一个 `[]` 有点烦。Python 还有个更懒的工具叫 `collections.defaultdict`。
```python
from collections import defaultdict
index = defaultdict(list) # 声明字典的值默认是列表
index[word].append(location) 
```




---

### 性能

文字先回顾了上一页的 `setdefault` ：
```python
# 终极写法（只搜索 1 次）
my_dict.setdefault(key, []).append(new_value)
```
并给出了反面教材：
```python
# 笨办法（搜索了 3 次！）
if key not in my_dict:
    my_dict[key] = []
my_dict[key].append(new_value)
```
*   笨办法慢是因为 `if key not in my_dict` 做了一次哈希查找；`my_dict[key] = []` 算一次；最后 `my_dict[key].append` 又查一次。在几百万条数据的 NLP 词表统计里，多查两次能要了老命。所以**底层哈希查找越少越好**，这就是 `setdefault` 的价值。

---

### 3.5.1 `defaultdict`

虽然 `setdefault` 很好了，但每次都要打那十几个字母，还要传个 `[]` 进去，太麻烦了。

看这页的核心文字：**“实例化 `defaultdict` 对象时提供一个可调用对象，当 `__getitem__` 遇到不存在的键时，调用那个可调用对象生成一个默认值。”**

*   **翻译**：你建字典的时候，告诉它：“如果我找了一个不存在的键，你**别报错**，你帮我**造一个默认值**填进去再给我。”
*   比比拉布
    假设你写了 `dd = defaultdict(list)`，然后访问 `dd['new-key']`：
    1. 调用 `list()` 创建一个**新列表** `[]`。
    2. 把这个 `[]` 插入到字典的 `'new-key'` 键上。
    3. 返回这个 `[]` 的引用给你用。
*   **`default_factory`**：这就是你在创建 `defaultdict` 时传进去的那个函数（比如 `list`、`int`、`set`）。它被偷偷存成了这个字典的属性。

---

### 第三板块：示例 3-6 代码实战

看下方的示例代码：
```python
import collections

index = collections.defaultdict(list) # ❶ 极其关键

# ... 中间遍历读取文件的代码省略 ...

    # ❷ 爽到飞起的操作！
    index[word].append(location)
```
*   **解读**：
    *   看注释 ❶：只要声明 `defaultdict(list)`，字典就会自动填充一个[]列表进去
    *   看注释 ❷：直接写 `index[word].append(...)`。**没有 `get`，没有 `setdefault`，代码和普通的列表操作一模一样！** 这是因为当 Python 看到 `index[word]` 且发现没有这个词时，返回一个空列表，紧接着 `.append()` 就把位置存进去了。

---

### `defaultdict` 的三大应用场景



**场景 1：NLP 统计词频**
```python
from collections import defaultdict

# 默认值是 0，即遇到没见过的词，自动初始化为 0
word_counts = defaultdict(int) 

for word in text:
    # 直接加就行了，不用判断它在不在
    word_counts[word] += 1 
```

**场景 2：把数据集按类别分组**
```python
# 默认值是列表 []
images_by_class = defaultdict(list)

for img_path, label in dataloader:
    # 直接把路径塞进对应标签的列表里
    images_by_class[label].append(img_path)
```

**场景 3：构建图（Graph）数据结构（比如 GNN 里）**
```python
# 默认值是集合 set，自动去重
graph = defaultdict(set)

# 添加无向图的边
graph[node_a].add(node_b)
graph[node_b].add(node_a)
```

---

### 总结：

1.  **无脑用 `defaultdict` **：以后只要需求是“给字典里的某个键收集一系列的值（比如列表或集合）”，用 `defaultdict(list)`。
2.  **注意 `default_factory` 的匹配**：
    *   你想收集一堆东西不重复，就传 `set`。
    *   你想统计个数，就传 `int`（因为 `int()` 默认返回 `0`）。
    *   千万不能写 `defaultdict(0)` 或者 `defaultdict([])`，必须传**类名**（如 `int`、`list`），不能传实例。
3.  **一个坑**：如果你只是用 `word in defaultdict` 或者 `.get()` 去查询，它是**不会**触发默认值生成的。只有通过中括号 `[]` 去取值，才会触发。



---

### 递归

页面最上方的一段话：
> “递归：`__missing__` 方法的最后一行 `self[str(key)]` 将调用 `__getitem__` 方法，转而又调用 `__missing__` 方法。”

*   **深度剖析**：
    这句话描述了一个容易写出来的 Bug。假设你为了把所有的键都转成字符串，在自定义的 `__missing__` 里写了 `self[str(key)]`。
    结果执行逻辑变成了这样：
    1. 你查 `d[1]`，没找到，触发 `__missing__(1)`。
    2. 在 `__missing__` 里，你写了 `self['1']`，这又触发了 `__getitem__('1')`。
    3. 假设字典里连 `'1'` 也没有，Python 发现键缺失，**又一次**触发 `__missing__('1')`。
    4. 死循环了，程序直接卡死报错 `RecursionError`。

#### 解决——`__contains__`
为了避免查错，文字里说：“出于对行为一致性的考虑，也需要 `__contains__` 方法... 我们没有按照常规的 `key in self` 检查键，因为 `str(key) in self` 将递归调用 `__contains__` 方法。”

*   **翻译**：在自定义字典时，千万别在内部用 `key in self`，这会引发莫名其妙的连锁反应。正确的做法是**用 `self.keys()` 去查**（如 `key in self.keys()`），这样最安全，而且 Python 3 的 `keys()` 视图极快。

---

### 警告

> “用户自己定义的类，如果继承标准库中的映射，在实现 `__getitem__`、`get` 或 `__contains__` 方法时**不一定要回落到 `__missing__`** 方法...”

*   **解读**：很多人的直觉是：字典找不到键 -> 自动调用 `__missing__`。然而事实并非如此
*   只有 `d[k]` 这种通过中括号取值的语法，才可能会触发 `__missing__`。而 `d.get(k)` 和 `k in d` 会不会触发，完全取决于你继承的是谁，以及你怎么写代码。

---

### 3.5.3 标准库的“分裂”

这部分展示了 Python 官方标准库里，不同的“字典族”面对缺失键时，行为完全不一样（这其实是历史遗留问题）。

作者分了四种情况，我们直接当表格看：

| 继承的父类 | 实现情况 | 触发 `__missing__` 的方法 | 讲师避坑评价 |
| :--- | :--- | :--- | :--- |
| **`dict` 子类** | 仅实现 `__missing__` | **只有 `d[k]`** | `d.get(k)` 不会触发。这符合我们的直觉。 |
| **`UserDict` 子类** | 仅实现 `__missing__` | **`d[k]` 和 `d.get(k)`** | 因为 `UserDict` 的 `get` 底层是用 `d[k]` 实现的，所以“拔出萝卜带出泥”。 |
| **`abc.Mapping` 子类** (精简版) | 自己实现 `__getitem__`，但**不调** `__missing__` | **永远不触发** | 就算你写了 `__missing__`，它也是个摆设，根本不生效。 |
| **`abc.Mapping` 子类** (完整版) | 自己实现 `__getitem__`，且**主动调用** `__missing__` | **`d[k]`、`d.get(k)`、`k in d` 都会触发** | 全自动触发。但这要求你自己手写极其复杂的底层逻辑。 |

*   **总结**：
    **如果只是想用默认值，用 `defaultdict` 就行了！千万别自己去继承 `dict` 手写 `__missing__`！**
    除非你是在给开源框架写底层组件，否则自己瞎继承，很容易因为不同父类的底层实现差异，搞出一堆无法复现的 Bug。

---

### 实战

**场景 1：Hugging Face 的 `PretrainedConfig`**
 `config = AutoConfig.from_pretrained(...)`，然后写 `config.hidden_size`。其实它底层就是一个特殊的字典映射。如果你以后要自己重写底层的 Config 逻辑，去拦截用户输入的错误参数名（找不到就抛异常，或者给个默认值），你必定会用到 `__missing__` 或 `__getattr__`。

**场景 2：不要自己造轮子**

*   要默认值 -> 用 `defaultdict`
*   要安全取值不报错 -> 用 `d.get(k, default)`
*   要在原字典上修改 -> 用 `d.setdefault(k, default)`


---

**小结**：
1. 在 `__missing__` 内部，不要用 `self[key]`，容易死循环（递归）。
2. 标准库中不同字典子类，对 `__missing__` 的调用规则完全不统一。
3. **能用 `defaultdict` 解决的，不自定义类。**



---

### 警告

上一页讲了自定义字典子类会引发各种行为不一致，这页左上角的文字是警告：
> “以上 4 种情况的具体实现都做了简化处理... 最后，`__missing__` 的逻辑不要忘了，`setdefault` 和 `update` 的行为也受键查找的影响。”

*   **大白话**：最好不要继承 `dict` 并重写特殊方法，因为 `dict` 内部的方法（如 `update`、`setdefault`、`__getitem__`）互相调用，关系错综复杂。改了一个，可能其他地方就崩了。还是那句话：**能用官方提供的现成变体，就别自己造轮子。**

---

### 3.6.1 `collections.OrderedDict`（有序字典）


> “自 Python 3.6 起，内置的 dict 也保留键的顺序。使用 OrderedDict 最主要的原因是编写与早期 Python 版本兼容的代码。”

*   **讲解读**：既然现在的普通 `dict` 已经能保持插入顺序了，那 `OrderedDict` 难道就废了吗？**并没有！** 它比普通 `dict` 还是要有优势的：

#### 1. 改变插入顺序：`move_to_end(k)`
*   普通字典一旦插入，顺序就定死了。但 `OrderedDict` 可以把某个键**移动**到最末尾（或者最前面）。
*   比如在处理特征或者做缓存时，可以把刚刚用过的数据移到末尾。

#### 2. `popitem(last=True/False)`
*   普通字典只能按 LIFO（后进先出）弹出一个键值对。
*   `OrderedDict` 可以设置 `last=False`，变成 **FIFO（先进先出）**，从头部弹出最老的数据。

#### 3. 应用：LRU 缓存
*   **LRU（Least Recently Used，最近最少使用）** 是计算机里经典的缓存淘汰算法。
*   靠 `OrderedDict`。访问一个数据，用 `move_to_end` 把它移到末尾；当缓存满了，用 `popitem(last=False)` 把最前面的（最久没用的）踢掉。貌似PyTorch 的数据加载器底层就有类似思想）。

---

### 3.6.2 `collections.ChainMap`（链式映射）

专门用来处理**多重查找**。

#### 1. 它是怎么工作的？
文字说：“ChainMap 实例存放一组映射，可作为一个整体来搜索。查找操作按照输入映射在构造函数调用中出现的顺序执行，一旦在某个映射中找到指定的键，旋即结束。”

*   **打比方**：把 `ChainMap` 想象成穿在身上的几件衣服。你要找一个口袋里的钱。你先摸外套（字典 A），如果没有；再摸里面的衬衣（字典 B）；再没有，摸裤衩（字典 C）。找到就停，全都没有就报错（或者调用 `__missing__`）。

#### 2. 代码示例
```python
>>> d1 = dict(a=1, b=3)
>>> d2 = dict(a=2, b=4, c=6)
>>> from collections import ChainMap
>>> chain = ChainMap(d1, d2)
>>> chain['a']
1       # 找到了 d1 里的 a，直接返回，d2 里的 a 被无视
>>> chain['c']
6       # d1 里没有 c，去 d2 里找到了
```
*   **解读**：因为 `d1` 放在前面，所以它的优先级最高。

#### 3. 底层特性
> “ChainMap 实例不复制输入映射，而是存放映射的引用。ChainMap 的更新或插入操作只影响第一个输入映射。”

*   **喵喵喵**：
    *   **不复制数据**，省内存，只是拿几根指针指着原来的字典。
    *   写 `chain['d'] = 100`，这个数据**只会**被加到 `d1` 里，即使`d2` 里也加过 `d`，这里也会被 `d1` 挡住。

---

### 配置管理器！

**场景 1：PyTorch 的 `state_dict`**
`torch.save(model.state_dict(), ...)` ，打印出来的 `state_dict` 里面层与层的顺序，底层其实就是类似 `OrderedDict` 的实现。它保证了在加载权重时，各层参数能按顺序严格对应上。

**场景 2：神级配置合并（`ChainMap`）**
在训练模型时，我们经常会有：
*   **默认配置**（`default_config`）
*   **环境配置**（`env_config`，比如测试环境改小 batch_size）
*   **实验配置**（`exp_config`，比如改了 lr）

如果每次修改都合并字典，非常麻烦。用 `ChainMap` 你就可以实现**优先级覆盖**：
```python
from collections import ChainMap

# 优先级：实验 > 环境 > 默认
config = ChainMap(exp_config, env_config, default_config)

# 取值时，自动按最高优先级查找
lr = config['learning_rate'] 
```
并且你在代码里动态修改配置 `config['epochs'] = 10`，它只会修改最高优先级的 `exp_config`，不会污染底层配置。

**总结：**
1. 想淘汰最老的数据做缓存（LRU） -> 用 `OrderedDict`。
2. 想多层优先级查字典（配置文件） -> 用 `ChainMap`。
3. 现代的 Python 开发中，不要为了“有序”而去用 `OrderedDict`，除非你需要用到 `move_to_end` 等特殊功能。


---

###  `ChainMap` 的收尾（作用域与更新）


```python
>>> chain['c'] = -1
>>> d1
{'a': 1, 'b': 3, 'c': -1}
```
*   **回顾**：上一页说过，`ChainMap` 更新或插入数据，**只影响它接收的第一个字典（最高优先级）**。这里给 `c` 赋值 `-1`，实际上只改了 `d1`，`d2` 里的 `c:6` 不变。
*   **补充**：“ChainMap 可用于实现支持嵌套作用域的语言解释器... 模拟 Python 查找变量的基本规则。”
    *   **大白话**：Python 找变量时，是先在**局部作用域**（局部字典）找，找不到去**全局作用域**（全局字典）找，再找不到去**内置作用域**（`builtins` 字典）找。`ChainMap` 原本就是为了完美模拟这个机制而设计的（把局部、全局、内置三个字典串起来）。

---

### 3.6.3 `collections.Counter`（比较常见）

作者原话：“这是一种对键计数的映射。**更新现有的键，计数随之增加**。可用于统计可哈希对象的实例数量，或者作为多重集（multiset）使用。”

*   **实战**：如果你搞 NLP（自然语言处理），这个类十分常见，构建词表（Vocabulary）时，你需要统计哪个词出现的频率最高，`Counter` 就是为了干这个的。

#### 1. 基础用法与 `update`
```python
>>> ct = collections.Counter('abracadabra')
>>> ct
Counter({'a': 5, 'b': 2, 'r': 2, 'c': 1, 'd': 1})

>>> ct.update('aaaaazzz')
>>> ct
Counter({'a': 10, 'z': 3, 'b': 2, 'r': 2, 'c': 1, 'd': 1})
```
*   **解读**：扔一个字符串（或列表）进去，它内部会自动遍历并统计字符出现的次数。`update()` 就是在原有基础上继续累加。

#### 2. 提取 Top N：`most_common(n)`（常用）
```python
>>> ct.most_common(3)
[('a', 10), ('z', 3), ('b', 2)]
```
*   **解读**：返回一个**列表**，里面装着按频次从高到低排序的前 `n` 个**元组**。
*   **NLP 实战**：做文本分析时，要找“出现最多的前 1000 个词”来构建词表，直接 `vocab = [word for word, count in ct.most_common(1000)]` 就搞定了。

#### 3. 数学运算
文字里提到：“+ 运算符... 实现了组合计数的数量”。这是 `Counter` 的运算功能。如果有两个不同文档的词频字典，`ct1 + ct2` 就能直接把两个文档的词频合并（对应的值相加）。甚至还能做减法 `ct1 - ct2`，找出这个词在 A 文档比 B 文档多出现了几次。

---

### 3.6.4 `shelve.Shelf`（硬盘上的字典）

篇幅不大，但很有意思。

*   **原理解释**：“标准库中的 `shelve` 模块持久存储**字典串键与（以 pickle 二进制格式序列化的）Python 对象之间的映射**。”
*   **大白话**：普通的字典存在内存里，程序一关就没了。`shelve` 就像一个**文件柜**（shelf 的意思就是架子）。你把字典存进去，它会直接写到硬盘上。下次程序启动，你可以重新打开这个文件柜，像用普通字典一样读取里面的数据。 那个泡菜坛放在架子上的比喻自己去体会（如果你是老绷家的话）
*   **注意事项**：
    1.  `shelve.Shelf` 是 `abc.MutableMapping` 的子类，所以字典的方法它全有。
    2.  它默认有 `sync`（同步）和 `close`（关闭）方法，所以**必须用 `with` 语句**（或者手动关闭）来确保数据完整写入硬盘。
    3.  **规定**：它的键（Key）**必须是字符串**因为它底层依赖的是个简单的键值数据库（DBM），不支持复杂的键类型。

*   **ML/DL 实战**：想把每个 epoch 的 loss、accuracy 详细记录下来，但不想为了这点小数据动用庞大的数据库。用 `shelve` 存成文件，随时可以写个脚本加载出来画图，轻量方便。

---

### 总结与实战串联

1.  **`Counter`**：下次面试或写代码，遇到“统计词频”、“找出现次数最多的元素”、“求集合交集并集”，用 `Counter`
2.  **`shelve`**：用来做轻量级持久化，保护你的数据不丢。
3.  **`ChainMap`**：用来管理多层级配置。



---

### 左上角的安全警告（`pickle` 与 `shelve` 的隐患）

*   **文字提炼**：“`shelve` 模块使用 `pickle` 模块... 在极为简单的情况下，使用 `pickle` 解决问题之前，请务必阅读 Ned Batchelder 写的 ‘pickle's nine flaws’。”
*   **风险**：`shelve` 底层是用 `pickle` 把 Python 对象序列化存进硬盘的。**`pickle` 极度不安全！**
    *   为什么？因为反序列化（加载）一个 `.pkl` 或 `.pt` 文件时，Python 可能会执行文件里的任意代码。如果你从网上下载了一个来路不明的预训练模型权重文件，用 `torch.load()` 加载，你的电脑可能就被黑客植入了木马。
    *   尽量用安全的格式（如 `.safetensors`、JSON）代替。必须加载不可信的 pickle 时，一定要用 `with` 语句结合特定的安全参数（比如 PyTorch 的 `weights_only=True`）。

---

### 3.6.5 子类应继承 `UserDict` 而不是 `dict`

原话：“创建新的映射类型，最好扩展 `collections.UserDict`... 继承 `UserDict` 则没有这些问题。”

#### 为什么不能继承 `dict`？
文字解释：“内置的 `dict` 在实现上走了一些捷径... 如果继承 `dict`，那就不得不覆盖一些方法。”
*   **底层剖析**：Python 的内置 `dict` 是用 C 语言写的。如果写 `class MyDict(dict)`，并且重写了 `__setitem__`（比如你想在每次赋值时打印一句话）。你会发现，当你用 `my_dict.update(...)` 或者 `my_dict.setdefault(...)` 的时候，**你重写的方法不生效！** 因为它们底层的 C 代码直接绕过了 Python 的方法。
*   **`UserDict`**：`UserDict` 是一个纯 Python 写的类，它内部维护了一个叫 `data` 的普通字典。继承 `UserDict` ，所有的 `update`、`get`、`setdefault` 就会调用你重写的 `__setitem__`。**行为一致性**。

---

### 示例 3-9 代码精讲（完美的自定义字典）

这段代码定义了一个叫 `StrKeyDict` 的类，**不管你传进来的是数字键还是字符串键，统统在底层转成字符串。** （比如存入 `1`，取的时候用 `'1'` 也能取出来）。


```python
import collections

class StrKeyDict(collections.UserDict):
    # ❶ 缺失键处理
    def __missing__(self, key):
        if isinstance(key, str):
            raise KeyError(key) # 如果是字符串还找不到，直接报错
        return self[str(key)]   # 如果不是字符串，转成字符串再试一次

    # ❷ 查询与包含判断
    def __contains__(self, key):
        return str(key) in self.data # 内部用 self.data 查

    # ❸ 赋值与插入
    def __setitem__(self, key, item):
        self.data[str(key)] = item # 强行把所有的键转成字符串
```

*   **逐行解析**：
    *   **注释 ❸ `__setitem__`**：。 `my_dict[1] = 'a'`，底层其实存成了 `data['1'] = 'a'`。因为父类 `UserDict` 保证了所有的更新操作都会走这个方法，所以无论怎么存，键永远是字符串。
    *   **注释 ❷ `__contains__`**：`key in my_dict` 时，底层调用这个方法。因为底层存的是 `data`，所以去 `self.data` 里查，不会触发死循环。
    *   **注释 ❶ `__missing__`**：当你用 `my_dict[2]` 取不到东西时，会触发这里。如果传进来的是数字 `2`，它会自动帮你转成 `'2'` 再去查。如果是字符串还没查到，直接抛错。

---

### 实战

**场景：防止模型配置项拼写错误**
在写深度学习框架的 `Config` 类时，用户有时会手滑写成 `config[0] = "Adam"`。如果是用普通的 `dict`，这很容易导致后续读取 `config['optimizer']` 时崩溃。
如果你用了类似 `StrKeyDict` 的类，强行把所有的键转成字符串，就能有效避免很多莫名其妙的 KeyError。

**总结：**
1.  以后如果想自定义字典， `class MyDict(collections.UserDict)`。
2.  重写 `__setitem__` 来控制所有的写入操作。
3.  重写 `__contains__` 来控制判断逻辑，内部用 `self.data` 防止死循环。
4.  警惕 `pickle` 的安全风险。


---

### `StrKeyDict` 的收尾

看左上角的注释 ②、③ 和文字部分：
*   文字说：“由于 `UserDict` 扩展 `abc.MutableMapping`，因此使 `StrKeyDict` 成为一种功能完整的映射方法，是从 `UserDict`、`MutableMapping` 或 `Mapping` 继承的方法。”
*   **重点看这句话**：“`update` 也可以直接调用，`__init__` 也使用它从其他映射、键值对或可迭代对象加载实例... **最终会调用子类实现的 `__setitem__`**。”

*   **解读**：内置 `dict` 的 `update` 会绕过重写的方法，`UserDict` 解决了这个问题。
    写 `my_dict.update({'1': 'A'})`，底层会遍历这个字典，然后调用重写的 `__setitem__('1', 'A')`，从而把键强行转成字符串。

---

###  `MappingProxyType` 的诞生

*   **故事背景**：Antoine Pitrou（Python 核心开发者）提出了 PEP 455，想往标准库里加一个叫 `TransformDict` 的东西。
*   **否决**：Raymond Hettinger（对，就是发明 `sorted` 底层算法 Timsort 的那位）拒绝了，理由是这玩意儿还不够通用。
*   为了做实验，Pitrou 写了一个补丁，后来从这个补丁里提取出了一个独立的模块 `transformdict.py`。
*   最终虽然 PEP 455 没进，但催生了一些第三方库（比如文中提到的 `Pingo` 硬件编程库）。

---

### 3.7 不可变映射（`MappingProxyType` 登场）

作者说：“标准库提供的映射类型都是可变的... 如果防止被人无意中更新... `types` 模块提供的 `MappingProxyType` 是一个包装类，把传入的映射包装成一个 `mappingproxy` 实例，**这是原映射的动态代理，只可读取**。”

#### 示例 3-10 代码拆解：
```python
>>> from types import MappingProxyType
>>> d = {1: 'A'}
>>> d_proxy = MappingProxyType(d) # 给字典 d 只读了
>>> d_proxy
mappingproxy({1: 'A'})

>>> d_proxy[1] # 读取没问题
'A'

>>> d_proxy[1] = 'B' # 尝试修改
TypeError: 'mappingproxy' object does not support item assignment
```
*   **解读**：这个 `d_proxy` 也是一种view

---

### 讲师补充


#### “动态”代理

```python
>>> d = {1: 'A'}
>>> d_proxy = MappingProxyType(d)
>>> d[1] = 'B'    # 直接修改原字典 d
>>> d_proxy[1]    # 代理视图会跟着变
'B'
```
`MappingProxyType` **不是深拷贝**。它只是限制了你通过它去修改，但管不住别人直接去改原字典。如果要绝对的安全，得在构造前把原字典深拷贝一份。

#### 不可变配置
**超参数（Hyperparameters）**的保存
**标准写法**：
```python
from types import MappingProxyType

config = {'lr': 0.001, 'batch_size': 32, 'optimizer': 'Adam'}
immutable_config = MappingProxyType(config) 
# 之后把 immutable_config 传给模型
```

#### 比它更常用的配置方案——`dataclass(frozen=True)`
其实在 PyTorch 和 Hugging Face 的源码里，比起 `MappingProxyType`，更常见的是一种更现代的方式来锁定配置：**冻结的数据类**。

```python
from dataclasses import dataclass

@dataclass(frozen=True) # 加了这个参数，整个类就不可变了
class ModelConfig:
    lr: float = 0.001
    batch_size: int = 32

config = ModelConfig()
# config.lr = 0.002 # 报错：dataclasses.FrozenInstanceError
```
相比于 `MappingProxyType`，这种写法有类型提示（IDE 会自动补全）。

---

**总结：**
1. 继承 `UserDict` 只需重写 `__setitem__`，就能自动接管 `update` 和 `__init__`。
2. `MappingProxyType` 提供了只读代理，但它是“动态”的（原字典变它也会变）。
3. 保护超参数要么用 `MappingProxyType`，要么用 `@dataclass(frozen=True)`（更推荐）。



---

### 代码验证`MappingProxyType` 的“动态”


```python
>>> d_proxy[2] = 'x'
TypeError: ... # ❷ 不能通过 d_proxy 更改映射

>>> d[2] = 'B'  # 直接改原字典 d
>>> d_proxy
mappingproxy({1: 'A', 2: 'B'}) # ❸ 代理视图立刻跟着变了
```
*   **解读**：这段代码证明了，`mappingproxy`没有在创建时复制数据，。
*   文字提到在硬件编程场景中，比如控制板子的引脚（`Board.pins`），通过这层代理暴露给客户端，客户端就只能看，不能随便拔插（修改）。

---

### 3.8 字典视图的底层真相

原话：“`dict` 的实例方法 `.keys()`、`.values()` 和 `.items()` 分别返回 `dict_keys`、`dict_values` 和 `dict_items` 的实例。这些字典视图是 `dict` 内部实现使用的数据结构的**只读投影**。”

*   **大白话**：在 Python 2 时代，调用 `d.keys()`，内存会里建一个装满所有键的列表（List）。但在 Python 3 里，它返回的是一个“视图”。
*   **什么是视图？** 就像你在窗户外面看房间里的东西，窗玻璃本身不占多大体积。视图**不复制任何数据**，它只是提供了一种途径，让你能看到数据。如果你在房间里面（原字典）加了个椅子，你在窗户外面马上就能看见。说了很多了，以后直接就用了

---

### 示例 3-11 代码逐行

核心特性：

#### 1. 获取视图与长度
```python
>>> d = dict(a=10, b=20, c=30)
>>> values = d.values()
>>> len(values) # ❺
3
```
*   视图可以求长度，因为它清楚到底有多少个键值对。

#### 2. 转为列表（占据新内存）
```python
>>> list(values) # ❻
[10, 20, 30]
```
*   一旦你用 `list()` 把它包起来，数据就会复制一份塞进一个新列表里。

#### 3. 反向迭代
```python
>>> reversed(values) # Python 3.8 新增
<dict_reversevalueiterator object at ...>
```
*   它可以反向遍历字典。

#### 4. 不支持索引和切片
```python
>>> values[0]
TypeError: 'dict_values' object is not subscriptable
```
*   **视图可以迭代，但不能通过下标取值！**  `d.values()[0]` 会报错。如果想取第一个值，要么转成 `list(d.values())[0]`，要么用迭代器 `next(iter(d.values()))`。

---

### 补充

1.  **为什么 `keys()` 和 `items()` 可以像集合一样做交并差，但 `values()` 不行？**
    *   `d.keys()` 返回的是 `dict_keys` 视图，可以写 `d.keys() & {a, b}` 求交集。
    *   但 `d.values()` 不能做交集。因为字典的**键是唯一的**，但**值是可以重复的**。如果有两个键对应的值都是 `10`，怎么求交集去重？所以 Python 在设计上直接禁止 `values()` 的集合操作。
2.  **动态性验证**：遍历 `d.items()` 的同时，如果去 `d` 里面插入新数据，Python 会直接抛出 `RuntimeError: dictionary changed size during iteration`。所以不要在遍历视图的时候修改原字典。

---

### ML/DL 实战


**场景 1：遍历模型参数**
实际上，PyTorch 的底层遍历机制完全借鉴了字典视图的思想。它通过**生成器（Generator）和视图（View）**，按需一个个地把参数吐出来。

**场景 2：超参数提取**
在写 DataLoader 的时候，你有一个配置字典 `config = {'batch_size': 32, 'shuffle': True, ...}`。如果你用 `list(config.keys())` 去提取所有的键，多了一次拷贝。直接遍历 `for key in config.keys():`，走的全是底层 C 语言的视图投影，速度快，内存开销小。

**讲师**：
1. `MappingProxyType` 是动态只读代理，非拷贝。
2. 字典视图（View）是**动态窗口**。
3. 看到 `TypeError: 'dict_values' object is not subscriptable`，立刻想到：**视图不支持索引**，实在要取数就转 `list()`。


---

### 视图


```python
>>> d['z'] = 99
>>> d.values()
dict_values([10, 20, 30, 99]) # ❹ 原字典变了，视图立刻跟着变
```
*   **解读**：这就叫**动态视图**。在原字典里插了一个 `'z': 99`，`values()` 这个窗口里立即就多出了 `99`。

#### 报错演示：
```python
>>> type({}.values())
<class 'dict_values'>
>>> dict_values(10, 20, 30) # 尝试自己创建一个视图
TypeError: cannot create 'dict_values' instances
```
只有字典自己能产出视图。我们自己搞不出来

---

### 3.9 字典如何高效

核心点：
1.  **用哈希表实现，极快**。
2.  **键必须是可哈希的**（老生常谈了）。
3.  **处理冲突**：如果有两个键算出来的哈希值一样（这很常见），Python 会通过计算偏移量，稍微挪一下位置再去比对。
4.  **紧凑**：“CPython 3.6 中，dict 的内存布局更为紧凑，顺带的副作用是键的顺序得以保留。”

---

### 补充

极其高级的内存优化技术，我来帮你展开：

#### 补充点 1：注 8 —— 实例属性的“键共享字典 (Key-Sharing Dictionary)”
*   文字说：“因为实例的 `__dict__` 属性中存储的键是共享的，依附在各个实例上。”
*   **喵喵喵**：在 Python 里，你创建一个类的 10000 个实例（比如 10000 个 `Cat` 对象），每个实例都有自己的 `__dict__` 来存属性（`self.name`, `self.age` 等）。如果每个实例都存一份完整的 `{'name': ..., 'age': ...}` 键名，内存就炸了喵。
*   CPython 3.3 以后，让这 10000 个实例**共享同一份键名列表**，每个实例内部只存一个极小的数组来对应具体的**值**。这样能极大节省内存。

#### 补充点 2：注 9 —— `__slots__`
*   文字提到：“除非另有 `__slots__` 属性”（第 11.11 节会详细讲）。
*   假设要创建几百万个对象，且这些对象只有少数几个固定属性，用普通的类会极慢且耗内存（因为每个对象都要建一个庞大的 `__dict__`）。如果你在类里写 `__slots__ = ('name', 'age')`，Python 直接剥夺了该类的实例创建字典的能力，改用一个固定大小的数组来存属性。

---

### ML/DL 实战

在深度学习框架里，字典的底层的极致优化和 `__slots__` 简直无处不在：

**场景 1：计算图节点的内存优化（`__slots__` 的绝佳应用）**
在 PyTorch 或 TensorFlow 底层构建“计算图（Computational Graph）”时，一条前向传播可能会产生几百万个“节点”对象。
每一个节点可能只包含：`(操作类型, 输入张量, 输出张量, 反向传播函数)`。
如果每个节点都带一个庞大的 `__dict__` 字典，那显存直接爆了。所以底层框架源码里，这些核心节点类几乎**全都用了 `__slots__`** 。

**场景 2：KV Cache（大模型推理加速）**
在跑大语言模型（如 LLaMA、ChatGPT）时，有一个吃显存的东西叫 **KV Cache**（键值缓存）。为了解决长文本的生成速度，模型会把过去算过的注意力矩阵存起来，避免重复计算。
这里的“键（Key）”和“值（Value）”在底层物理内存的分布，完全依赖于现代硬件极致的紧凑内存分配策略。

**场景 3：字典的紧凑性在数据处理中的体现**
在处理自然语言（NLP）数据时，会经常用 `vocab = {'word': id}`。几万个词的字典，因为有“紧凑内存布局”（这块数组一分为二，一半放索引，一半放实际数据），查找速度依然是瞬时的，且占用空间极小。

**总结：**
1. 视图不能手搓，只能由字典生成，且随着原字典动态变化。
2. `dict` 在 3.6+ 版本里重构了内存布局，既保持了插入顺序，又省下了 20% 到 25% 的内存。



---

### PEP 412 键共享字典

这段文字解释了一个内存优化技术：**Key-Sharing Dictionary（键共享字典）**。

*   **翻译**：在 Python 3.3 以前，创建 10000 个对象，内存里就有 10000 个属性字典（`__dict__`），每个字典都要存一遍键名（比如 `'name'`、`'age'`）
*   现在的优化：类的所有实例**共享同一个键的哈希表**，每个实例内部只保留一个极小的指针数组来存具体的**值**。
*   这个底层优化（PEP 412）直接让面向对象程序的内存使用量减少了 **10%~20%**。

---

### 3.10 集合论的基础与去重演示

作者首先回顾了历史：`set` 和 `frozenset` 是内置类型。
*   **核心定义**：“集合是一组**唯一**的对象。集合的基本作用是**去除重复项**。”

看这段去重代码（上方）：
```python
>>> l = ['spam', 'spam', 'eggs', 'spam', 'bacon', 'eggs']
>>> set(l)
{'eggs', 'spam', 'bacon'}  # 不仅去重了，而且顺序是乱的
```
*  这就是集合的“无序性”。它底层是根据哈希值乱序排列的，所以**用 `set` 去重后不能保持原来的顺序**。

#### 如何“去重且保序”？

经典的技巧

```python
>>> dict.fromkeys(l).keys()
dict_keys(['spam', 'eggs', 'bacon'])
>>> list(dict.fromkeys(l).keys())
['spam', 'eggs', 'bacon'] 
```
*   **大白话**：`dict.fromkeys(l)` 会把列表里的每个元素当成字典的“键”创建字典，因为字典的键是唯一的，所以顺便完成了去重；又因为现代 Python 字典保证了插入顺序，所以实现了**去重保序**。

---

### 集合的“可哈希”铁律

作者强调：“集合元素必须是**可哈希**的对象。因此不能构建嵌套 `set` 实例的 `set` 对象。”

*   **解读**：因为 `set` 本身是可变对象（你可以往里 `add`），所以它不可哈希，**不能放入另一个 `set` 里面**。
*   用 `frozenset`（冻结集合）。它是不可变的，所以它可以被放进 `set` 中。

---

### 集合的四大数学运算

*   **并集（Union）**：`a | b` （把 a 和 b 里的东西全倒在一起并去重）。
*   **交集（Intersection）**：`a & b` （找出两者都有的元素）。
*   **差集（Difference）**：`a - b` （在 a 里面，但不在 b 里面的元素）。
*   **对称差集（Symmetric Difference）**：`a ^ b` （在 a 或 b 里，但不同时在两者的元素）。

底部文字提到一个应用场景：从海量邮件地址（haystack）中，找出黑名单（needles）里哪些地址出现过。用 `&`（交集）

---

### 补充

1.  **集合的“真值”判断**：空集合 `set()` 在布尔上下文中是 `False`。但注意，**不能写 `s = {}` 来表示空集合**！`{}` 表示的是空字典。创建空集合必须用 `set()`。
2.  **集合推导式**：和列表推导式 `[x for x in y]`、字典推导式 `{k:v for ...}` 一样，集合也有推导式：`{x for x in iterable}`。
3.  **性能陷阱**：虽然集合的 `in` 操作是 `$O(1)$` ，但如果元素是不可哈希的（比如列表），必须先把它们转成元组，这个转换过程（`tuple(item)`）是很耗时的。如果是小规模数据，用 `list` 直接遍历可能反而更快。

---

### ML/DL 实战

**场景 1：NLP 词表构建（去除重复词汇）**

```python
vocab = set() 
for text in corpus:
    words = tokenizer(text)
    vocab.update(words) # 瞬间去重
```
比起用列表判断 `if word not in list`，用集合去重的速度快了成百上千倍。

**场景 2：训练集与验证集的“数据泄露”检查**
在分割数据集时，最怕的就是同一张图片既在训练集又在测试集里（这叫数据泄露）。用集合一行代码就能交叉验证：
```python
train_set = set(train_paths)
test_set = set(test_paths)
if train_set & test_set: # 如果有交集
    print("警告：存在数据泄露！")
```

**场景 3：类别标签统计**
在做图像分类时，需要先知道自己手里的数据集到底有多少个不同的类别（多分类任务）。直接 `len(set(all_labels))` 就能算出类别数。

**讲师总结**：
1. 去重用 `set()`；去重且保序用 `list(dict.fromkeys(...))`。
2. `set` 不能嵌套 `set`，必须用 `frozenset`。
3. `|`、`&`、`-`、`^` 



---

### 示例 3-12 vs 3-13


#### 1. 传统循环法（示例 3-13）
```python
found = 0
for n in needles:
    if n in haystack:
        found += 1
```
*   **解读**：这是 C 语言/Java 程序员最熟悉的写法。但这有两个问题：
    1.  **代码长**：占了 4 行。
    2.  **慢**：如果 `haystack` 是列表（List），`if n in haystack` 每次都要从头到尾遍历一遍

#### 2. 集合求交集法（示例 3-12）
```python
found = len(needles & haystack)
```
*   因为 `set` 底层是哈希表，`&` 求交集的时间复杂度是 `$O(1)$`，加上底层是 C 语言实现，速度快（书中举例：1000个元素在1000万数据中查找，只需 0.3 毫秒）。

#### 3. 两者的局限性
*   文字指出：示例 3-13（循环法）虽然慢，但它不挑，你传列表、元组、生成器都行。
*   示例 3-12（`&` 法）非常挑，**两边必须都是 `set` 类型**，否则报错。

---

### 示例 3-14

为了兼容任何可迭代对象，又想要集合的极速，作者给了第三种写法：
```python
found = len(set(needles) & set(haystack))
# 另一种方式
found = len(set(needles).intersection(haystack))
```
*   **解读**：这招叫**“先转换，再运算”**。代价是你要花一点点时间去把 `list` 转换成 `set`。文字特别提醒：“如果 `needles` 和 `haystack` 中有一个本身就是集合，那么第二种方式比示例 3-13 开销更小”。因为底层判断出你已经是集合了，就不会再复制一次。

---

### 3.10.1 语法陷阱


> “空 `set` 没有字面量表示法，必须写作 `set()`。”
> “创建空 `set`，务必使用不带参数的构造函数，即 `set()`。倘若写成 `{}`，则创建的是空 `dict`——这一点在 Python 3 中没有变化。”

*   **代码演示**：
    ```python
    >>> s = {1}       # 带有元素，Python 知道是 set
    >>> type(s)
    <class 'set'>
    ```

---

### 补充

#### 补充 1：什么时候必须用 `frozenset`（冻结集合）？
你可能会问，既然 `set` 这么好用，为啥还要搞个 `frozenset`？
除了上一页讲的“不可变”特性，更核心的原因是：**只有 `frozenset` 才能作为字典的键（Key）或者另一个集合的元素。**
```python
# set 不能嵌套 set，但可以嵌套 frozenset
s1 = {1, 2, 3}
fs1 = frozenset(s1)
s2 = {fs1, 4, 5} # 完美运行

# frozenset 可以当字典的键
my_dict = {fs1: "这是不可变集合作为键"}
```

#### 补充 2：集合推导式（Set Comprehension）
我们前面学过列表推导式和字典推导式，其实集合也有。语法和字典很像，只是没有冒号：
```python
s = {x**2 for x in range(5)}  # 结果：{0, 1, 4, 9, 16}
```
它底层就是用大括号 `{}` 包起来的。

---

### 实战：集合交集


**场景 1：检查数据泄露（Data Leakage）**
在做机器学习时，训练集和测试集绝对不能有重叠。用集合交集查：
```python
train_ids = set(train_dataset.ids)
test_ids = set(test_dataset.ids)

# 如果交集不为空，说明数据泄露了，模型表现会虚高
if len(train_ids & test_ids) > 0:
    raise ValueError("警告：发现数据重叠！")
```

**场景 2：目标检测的 IoU（Intersection over Union）**
在做目标检测（比如 YOLO）时，评估预测框和真实框是否重合，用的核心指标叫 IoU。它的公式就是：**两个框面积的交集 / 两个框面积的并集**。
虽然底层是算面积（像素数），但逻辑正是“找公共部分”。
```python
# 伪代码
intersection_area = area(pred_box & true_box) # 交集
union_area = area(pred_box | true_box)        # 并集
iou = intersection_area / union_area
```

**场景 3：NLP 里的词表对比**
比较微调模型（Fine-tuned）和预训练模型（Pre-trained）的词表有什么不同：
```python
old_vocab = set("hello world".split())
new_vocab = set("hello python".split())
# 找新增的词
added_words = new_vocab - old_vocab
```

**总结**：
1. 能不用 `for` 循环去求交集，就不用
2. 遇到非集合数据，先 `set()` 转一下再求交集。
3. 空集合只能用 `set()` 创建，`{}` 是空字典。


---

### `set.pop()` 的随机性

```python
>>> s = {1, 2, 3}
>>> s.pop()
1
```
*   **解读**：集合也有 `pop()` 方法，用来弹出一个元素。但注意，**因为集合是无序的，它弹出的顺序完全不可控**。这里弹出 `1` 只是恰好因为 `1` 在底层哈希表中的位置排在最前面。

---

### 3.10.2 集合推导式

文字原话：“集合推导式早在 Python 2.7 就已出现，与 3.2.1 节讲到的字典推导式同时引入。”
*   **语法区别**：用大括号 `{}`，且没有冒号（有冒号就是字典）。
*   **示例 3-15 代码拆解**：
    ```python
    >>> from unicodedata import name
    >>> {chr(i) for i in range(32, 256) if 'SIGN' in name(chr(i), '')}
    {'§', '=', '+', '<', '>', '|', ...}
    ```
    *   **大白话**：`range(32, 256)` 遍历了所有的 ASCII 和扩展 ASCII 字符。`chr(i)` 把数字变成字符。`name(...)` 是查询这个字符的官方名字（比如 `+` 叫 PLUS SIGN）。然后通过 `if 'SIGN' in ...` 过滤出名字里带“SIGN”的字符，塞进集合并自动去重。
    *   作者特意说明，注意代码在 32-255 范围内，输出的顺序和数字顺序是不一样的（这就是无序性）。

---

### 3.11 集合的实现与性能

“`set` 和 `frozenset` 类型都使用**哈希表**实现。”

*   **特征**：
    1.  元素必须可哈希（不可变）。
    2.  **成员测试极高效率**：无论有 10 个还是 1000 万个元素，`if x in my_set` 都是瞬间完成的（`$O(1)$`）。
    3.  **内存占用大**：这是哈希表的通病。为了减少“哈希冲突”（两个元素抢同一个位置），哈希表必须预留大量的空闲槽位。

---

### 彩蛋（注 10：编译期优化）

**常量折叠（Constant Folding）**。
> “只有求解一个集合字面量时才有加速效果... 从 `dis` 模块导入 `dis` 函数，反汇编 `set` 字面量... `dis(set([1]))` 和 `dis({1})` 的字节码。”

*   **解密**：
    *   如果你写 `my_set = set([1, 2, 3])`，Python 运行到这行时，要先建列表 `[1,2,3]`，再传给 `set()` 函数去转换。这很慢。
    *   如果你写 `my_set = {1, 2, 3}`，Python 解释器在**编译成字节码**（代码还没开始跑）的时候，就直接在内存里把这三个元素组装成一个 `frozenset` 常量了,程序运行时，直接拿出来用。
    *   注 10 里说的 `dis`，就是用来看 Python 代码执行了哪些 C 语言级别的指令的。

---

### 实战

**场景 1：千万级词表的高频查询**
在 NLP 任务中，需要判断一个分词（Token）是不是特殊符号（如 `<PAD>`, `<UNK>`）。如果你用 `list` 存特殊符号。

**场景 2：Embedding 查表（Embedding Lookup）**
在 Transformer 和 PyTorch 中，最底层的一步操作叫 `Embedding Lookup`。词表有 5 万个词，要把输入句子的单词 ID 变成向量。每个词的 ID 就相当于哈希表的键，通过哈希计算直接跳到对应的矩阵行，瞬间取出向量。

**场景 3：框架编译优化（如 TVM、ONNX 编译器）**
刚才讲的注 10（常量折叠），深度学习编译器里关键的一步。使用 JIT（Just-In-Time 编译）或者 TorchScript 时，编译器会扫描图（Graph），如果发现某些节点（比如矩阵乘法）的输入全是可以提前算出来的“常量”，它就会在**编译期**直接把这些结果算出来（折叠掉），从而大幅减少运行时的计算量和显存占用。

**总结：**
1. `set` 无序，`pop()` 后无顺序。
2. 集合推导式 `{...}` 用于快速构建去重结构。
3. 集合是“空间换时间”的极致。
4. 字面量 `{}` 比 `set([])` 快得多，因为底层有“常量折叠”优化。


---

### 警告

这段文字解释了集合底层的**“扩容与重排”**机制。
*   **核心内容**：“元素的顺序取决于插入顺序... 如果两个元素具有相同的哈希码，则顺序取决于哪个元素先被添加到集合中。”、“在集合中添加元素后，现有元素的顺序可能会发生变化。”

*   **为什么顺序会变？**：
    因为集合底层是基于哈希表的。当集合越来越满（比如填充了三分之二），Python 为了保持极高的查询速度，会**把底层的数组扩容，并把所有元素重新“搬家”（重新哈希并分配位置）**。
    这就导致了**在用 `for` 循环遍历一个集合的时候，绝对、绝对不能在循环体里往集合里 `add` 或 `remove` 元素。** 否则一旦触发了扩容，元素的相对顺序全变，Python 会抛出 `RuntimeError: Set changed size during iteration`。

---

### 图 3-2 集合的 UML 族谱图

想自己“手搓”一个集合，需要实现哪些底层方法。
*   **`Collection`（基础抽象类）**：必须有 `__len__`、`__iter__`、`__contains__`。
*   **`Set`（不可变集合）**：斜体字代表抽象方法（必须实现）。它多了什么？`__le__`（小于等于，子集）、`__lt__`（真子集）、`__gt__` 等比较运算，以及 `__and__`（交集）、`__or__`（并集）等运算。只要实现这些，你的类就有了集合的数学运算能力。
*   **`MutableSet`（可变集合）**：继承了 `Set`，并增加了修改自身的操作，如 `add`、`discard`（删除，没找到不报错）、`remove`（删除，没找到报错）、`pop`、`clear`，以及带 `i` 前缀的“原地更新”运算（如 `__ior__` 对应 `|=`）。

---

### 表 3-2 集合运算对照表

这张表分上下两半：上半部分是**中缀运算符**，下半部分是**方法调用**。

#### 1. 常用四大运算
*   **交集**：`s & z`（返回新集合）
*   **并集**：`s | z`（返回新集合）
*   **差集**：`s - z`（在 s 中不在 z 中，返回新集合）
*   **对称差集**：`s ^ z`（只在其中一个集合中，返回新集合）

#### 2. 原地更新运算
你还可以用带等号的形式：`s &= z`、`s |= z`、`s -= z`、`s ^= z`。
*   **解读**：这就像 `a += 1` 一样，它是**就地修改** `s`，不会创建新的集合对象。如果你处理的是几百万个数据的大集合，用这种写法极其省内存。

#### 3. 运算符 vs 方法（区别）
*   **作者提示**：“中缀运算符（如 `&`）要求两个操作数均为集合，其他方法（如 `s.intersection(it)`）接受一个或多个可迭代对象”。
    *   这意味着：`set([1,2]) & [2,3]` 会直接报错（因为右边是列表），但 `set([1,2]).intersection([2,3])` 可以完美运行。

---

### 补充（PEP 448 的星号）

看表下方中间的文字，提到了 PEP 448：
> “如果你想使用 4 个可迭代对象合并后的结果创建一个集合，那么无须在现有的集合之上更新，就可以使用 `{*a, *b, *c, *d}` 句法。”

*   **补充**：如果你想把四个列表合并成一个没有重复元素的集合，有几种写法：
    *   老写法：`set(a) | set(b) | set(c) | set(d)`
    *   **现代写法**：`{*a, *b, *c, *d}`。星号 `*` 会先把列表拆包，`{}` 会把它们装进集合并且自动去重。

---

### ML/DL 实战

**场景 1：推荐系统的“召回与过滤”**
假设你在给用户推荐商品。你有两个集合：
*   `user_history`（用户买过的商品）
*   `hot_items`（今天最火的商品）
你想给用户推热门商品，但绝对不能推他已经买过的。
```python
recommend_items = hot_items - user_history # 差集：在热门里剔除历史购买
```


**场景 2：NLP 词表对齐（交集）**
你在做多语言机器翻译（比如中英）。你有一个中文词表 `set_zh` 和一个英文词表 `set_en`。你想知道两种语言中共同出现的标点符号或者数字有哪些：
```python
common_tokens = set_zh & set_en # 交集
```

**场景 3：数据增强后的数据集划分（对称差集）**
当你做交叉验证（Cross Validation）时，你需要验证“在 Fold 1 中，但不在 Fold 2 中”的数据。或者检查数据集是否有遗漏，`train_set ^ val_set ^ test_set` 如果结果为空，说明数据完美切分且无重叠。

**场景 4：标签去重（并集/字面量）**
构建多标签分类任务时，数据集可能分散在多个 JSON 文件里。你要提取所有的独立类别。
```python
all_labels = {*labels_json1, *labels_json2, *labels_json3}
```

**总结**：
1. 集合遍历时绝不能增删元素，否则会触发 Hash 重排报错。
2. 熟练掌握 `&`（交）、`|`（并）、`-`（差）、`^`（对称差）。
3. 优先使用 `{*a, *b}` 来合并多个可迭代对象，既快又省内存。

---

### 集合的四大数学运算

这里列出了集合的**方法（Methods）**和对应的**运算符（Operators）**。

#### 1. 交、并、差、对称差
*   **交集**：`s.intersection(it)` 对应 `s & z`。
*   **并集**：`s.union(it)` 对应 `s | z`。
*   **差集**：`s.difference(it)` 对应 `s - z`。
*   **对称差**：`s.symmetric_difference(it)` 对应 `s ^ z`。

#### 2. 补充（区别）
*   **运算符（`&`, `|`, `-`, `^`）**：**两边必须都是集合！** 如果 `{1, 2} & [2, 3]`，报错 `TypeError`。
*   **方法（`intersection`, `union` 等）**：**右边可以是任何可迭代对象！**（比如列表、元组、生成器）。`{1, 2}.intersection([2, 3])` 完美运行。

#### 3. 原地更新（带下划线的 `_update`）
*   表格里还有 `s.intersection_update(it)` 和 `s &= z`。这两者完全等价。
*   **解读**：**就地修改**。它不会生成一个新集合。

---

### 表 3-3 比较运算

集合不仅可以算，还可以比较。这在数学上叫“集合论”，在 Python 里，就是比谁包含谁。

#### 1. 子集与真子集
*   **`s <= z`**（`s.issubset(z)`）：判断 `s` 是不是 `z` 的**子集**。意思是，`s` 里面的东西，`z` 全都有。哪怕 `s` 和 `z` 完全一样，也返回 `True`。
*   **`s < z`**（真子集）：`s` 是 `z` 的子集，且 `s` **不等于** `z`（`z` 里至少多出几个元素）。

#### 2. 超集与真超集
*   **`s >= z`**（`s.issuperset(z)`）：判断 `s` 是不是 `z` 的**超集**。意思是，`s` 包含了 `z` 里的所有东西。

#### 3. 互斥与成员判断
*   **`s.isdisjoint(z)`**：判断 `s` 和 `z` 是不是不相交。如果交集为空，返回 `True`。
    *   **注意**：这个只能调方法，**没有**运算符表示。而且它的判定速度快（一旦发现一个交集元素就立刻返回 False）。
*   **`e in s`**：看 `e` 这个元素在不在集合里。

---

### 实战


**场景 1：找出模型漏掉的类别（差集）**
假设你的真实标签集合是 `true_labels = {'cat', 'dog', 'bird'}`，你的模型预测出了 `pred_labels = {'cat', 'dog', 'fish'}`。
你想看模型漏了啥，或者瞎猜了啥：
```python
missing = true_labels - pred_labels  # {'bird'}
extra = pred_labels - true_labels    # {'fish'}
```

**场景 2：检查数据集泄露（互斥 isdisjoint）**
在给大模型（如 LLaMA）准备微调数据时，绝对不能把测试集混进训练集。用 `isdisjoint` 一秒查出来：
```python
if not train_set.isdisjoint(test_set):
    raise ValueError("警告：训练集和测试集有重叠，数据泄露！")
```

**场景 3：检查框架依赖（子集判断）**
需要确保环境里已经装好了所有必需的包：
```python
required_packages = {'torch', 'numpy', 'pillow'}
installed_packages = {'torch', 'numpy', 'pillow', 'pandas', 'scipy'}

if required_packages <= installed_packages:
    print("环境已满足要求，开始运行！")
```

**场景 4：找出不同标签组合的特征（对称差）**
在特征工程里，想看看用户画像 A 和 B 到底有哪些不同的标签。
```python
diff_tags = tags_A ^ tags_B  # 得到 A 和 B 各自独有的标签
```

**总结**：
1. 表格（运算）：**用运算符（`&`, `|`）更快，但只能用集合；用方法（`intersection`）慢一点，但兼容万物。**
2. 表格（比较）：`<=` 是包含，`<` 是真包含，`isdisjoint` 是零交集。

---

### 表 3-4（`set` 与 `frozenset` 的本质差异）

看左上角的表格，这里列出了 `set` 和 `frozenset` 的方法对比。
*   **两者的共有方法**：`copy`、`len`、`iter`、`contains`（即 `in` 操作）。
*   **只有 `set` 才有的专属特权（左侧黑点）**：`add`、`clear`、`discard`、`remove`、`pop`。
*   **总结**：`frozenset`（冻结集合）因为**不可变**，所以直接去掉了所有会改变自身内容的方法。这也是为什么它能够作为字典的键（Hashable），而普通 `set` 不行。

---

### 3.12字典视图

看书页中间的文字和标题：“3.12 字典视图的集合运算... 探讨与 `frozenset` 行为非常相似的两种字典视图。”
*   **承接**：在 3.8 节（第 77 页），我们讲过 `d.keys()` 和 `d.items()` 返回的是动态视图。当时说它省内存。现在可知它不仅省内存，它还是**一个集合**

---

### 表 3-5集合运算
列出了 `frozenset`、`dict_keys`（字典的键视图）、`dict_items`（字典的元素视图）支持的所有操作。

*   **都支持**：交集（`&`）、并集（`|`）、差集（`-`）、对称差（`^`），以及子集（`<=`）、超集（`>=`）、互斥（`isdisjoint`）。
*   **稍微的差异**：`dict_items` 比较特殊，它里面装的是 `(key, value)` 元组。所以它的交集、并集是基于**整个键值对元组**来算的。

---

### 补充

#### 补充点 1：为什么表里没有 `dict_values`？
字典有三个视图：`keys`、`items`、`values`。但表 3-5 里**没有** `dict_values`
*   **原因**：集合的元素是**唯一**的。字典的“键”和“键值对”绝对不会重复，所以能当集合。但字典的“值”是允许重复的（比如两个键都对应 `10`）。因为有重复项，`values()` 视图**不支持**集合运算。如果你写 `d.values() & {10}` 会直接报 `TypeError`。

#### 补充点 2：运算后的类型变了吗？
如果你对字典的视图做交集运算，结果是什么类型？*   它通常会返回一个全新的**普通 `set` 对象**。也就是说，算完之后，它就不属于原来的字典了，变成了一块独立的内存。如果你想把结果转回列表，可以直接 `list(my_dict.keys() & other_set)`。

---

### 实战

**场景 1：对比两个模型的网络层（找差异）**
假设你在做迁移学习，你加载了一个预训练模型 `model_A`，你又自己写了一个模型 `model_B`。你想知道哪些层是预训练模型有，而你的模型没有的（或者反过来）：
```python
dict_A = model_A.state_dict()
dict_B = model_B.state_dict()

# 找 A 有但 B 没有的层（差集）
missing_layers = dict_A.keys() - dict_B.keys()

# 找两者共有的层（交集），这层可以直接加载权重
shared_layers = dict_A.keys() & dict_B.keys()
```

**场景 2：NLP 词表的交集与并集**
在处理自然语言数据时，你想对比“预训练词表”和“你当前数据集的词表”：
```python
vocab_pt = tokenizer.vocab.keys() # 这是一个 dict_keys 视图
vocab_data = set(my_dataset_words)

# 找数据集中有多少词是模型认识的（交集），不认识的就是 OOV（未登录词）
recognized_words = vocab_pt & vocab_data 
```

**场景 3：动态配置过滤**
你有一个巨大的配置字典，你只想挑出“超参数”部分传给模型初始化：
```python
config = {'lr': 0.01, 'batch_size': 32, 'model_name': 'bert'}
hyperparams_keys = {'lr', 'batch_size'}

# 直接用集合交集，提取出所有超参数
hyperparams = {k: config[k] for k in (config.keys() & hyperparams_keys)}
```

---

### 字典视图的集合实战


#### 1. 视图之间的运算（求交集）
```python
>>> d1 = dict(a=1, b=2, c=3, d=4)
>>> d2 = dict(b=20, d=40, e=50)
>>> d1.keys() & d2.keys()
{'b', 'd'}
```
*   **解读**：两个字典的 `keys()` 视图直接求交集，瞬间找出了共有的键。**注意**：运算结果返回的是一个全新的 `set` 对象（普通集合），而不是视图了。

#### 2. 视图与普通集合的混合运算
```python
>>> s = {'a', 'e', 'i'}
>>> d1.keys() & s
{'a'}
>>> d1.keys() | s
{'a', 'c', 'b', 'd', 'i', 'e'}
```
*   **解读**：不需要把 `d1.keys()` 转换成集合，它直接就能和普通集合 `s` 进行交、并、差运算。这省去了大量繁琐的转换代码。

---

### 限制

> “仅当 `dict` 中的所有值均可哈希时，`dict_items` 视图才可当作集合使用。倘若 `dict` 中有不可哈希的值，对 `dict_items` 视图做集合运算将抛出 `TypeError`。”

*   **剖析**：
    *   `d.keys()` 永远安全，因为字典的键必须是可哈希的。
    *   **但是 `d.items()` 不一样！** 虽然键是可哈希的，但**值不一定**。
    *   假设你有一个字典：`d = {'a': [1, 2], 'b': [3, 4]}`（值是**列表**）。
    *   如果写 `d.items() & {'a', 'b'}`，Python 会直接报错，因为 `items()` 包含的元组 `('a', [1, 2])` 里面的列表是**不可哈希**的，不能放进集合里。
*   在对 `dict_items` 做集合操作前，一定要确保你的字典里没有列表、字典等可变对象作为值。

---

### 3.13 本章小结精读

1.  **现代语法**：字典字面量更强大了，支持 `**` 拆包、`match/case` 模式匹配、推导式。
2.  除了原生 `dict`，`collections` 模块下还有：
    *   `defaultdict`（带默认值）
    *   `ChainMap`（多级查找）
    *   `Counter`（计数器，词频统计神器）
    *   `OrderedDict`（虽然原生 dict 已有序，但它的 `==` 比较会严格考虑顺序，且保留 `move_to_end` 方法）
    *   `UserDict`（写自定义字典的绝佳基类）
3.  **两大方法**：`setdefault`（更新可变值）和 `update`（批量合并）。
4.  **魔法**：`__missing__` 钩子，自定义找不到键时的行为。

---

### 补充

**视图的“动态性” 和 “运算结果的静态性”**
*   前面讲过，`d.keys()` 是一个**动态视图**。如果往 `d` 里加了新键，这个视图马上就能看到。
*   **但是**，一旦你执行了 `d1.keys() & d2.keys()` 这种运算，**结果是一个静态的 `set`**。你之后再修改 `d1`，刚刚算出来的那个 `set` 是不会跟着变的。这一点在做缓存或判断时要小心。

---

### 实战



**场景 1：Hugging Face 模型配置对比**
你在做模型微调时，拿到了官方预训练模型的 Config（字典）和你自定义的 Config（字典）。你想查一下你新加了哪些参数：
```python
pretrained_config = {'hidden_size': 768, 'num_layers': 12, 'vocab_size': 30000}
my_config = {'hidden_size': 768, 'num_layers': 12, 'vocab_size': 30000, 'lora_rank': 8}

# 用差集瞬间找出新增的配置项
new_params = my_config.keys() - pretrained_config.keys()
# 结果: {'lora_rank'}
```

**场景 2：PyTorch 加载权重时的严格匹配**
在 PyTorch 里，你用 `model.load_state_dict(weights, strict=False)` 时，其实就是在做集合运算。它会对比 `model.state_dict().keys()` 和 `weights.keys()`：
*   **交集**：正常加载的层。
*   **差集（模型有，权重没有）**：随机初始化的层（如最后新加的分类头）。
*   **差集（权重有，模型没有）**：被丢弃的层。
底层就是靠这种快速的哈希集合运算，瞬间判断出哪些参数需要对齐。

**场景 3：数据清洗时的集合运算**
在做 NLP 数据集清洗时，你有一个黑名单词表 `banned_words`（集合），你要过滤你的数据集 `dataset_vocab`（字典的键视图）：
```python
# 找出需要剔除的词
bad_words = dataset_vocab & banned_words
```

**总结：**
1. `d.items()` 做集合运算前提是它的“值”必须全可哈希。
2. 视图做集合运算返回的都是全新的 `set`。
3. 看到两个字典对比、找差集，最好用 `keys() - keys()`。
