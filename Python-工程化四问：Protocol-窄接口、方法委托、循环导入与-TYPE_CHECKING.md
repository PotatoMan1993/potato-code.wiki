> 写一个可扩展的 Agent / Skill 宿主系统时，绕不开四个问题：**能力怎么暴露才不越界？方法为什么不能老老实实写在类里？循环导入到底炸在哪？`if TYPE_CHECKING` 又是在糊弄谁？**
>
> 这篇把四个问题串成一条线：从接口契约设计 → 实现分层落地 → 依赖环的成因 → 类型侧解环的标准解法。每一节都给结论、给代码、给取舍。

---

## 目录

1. [窄接口：用 `Protocol` 挡住越界的手](#一窄接口用-protocol-挡住越界的手)
2. [方法委托：monkey patch 把生命周期拆出去，值不值？](#二方法委托monkey-patch-把生命周期拆出去值不值)
3. [循环导入：Python 允许它，但从不给它好脸色](#三循环导入python-允许它但从不给它好脸色)
4. [`if TYPE_CHECKING`：只给类型检查器看的 import](#四if-type_checking只给类型检查器看的-import)
5. [四问合一：一条完整的架构主线](#五四问合一一套完整的架构主线)
6. [速查表](#六速查表)

---

## 一、窄接口：用 `Protocol` 挡住越界的手

### 1.1 起点：Skill 需要一个"宿主能力面"

子模块（`skills` 包）执行时需要拿到当前主 Agent 和它背后的 Provider。最直白的写法是把整个 TUI App 对象传进去——然后 `skills` 包就和 UI 框架彻底焊死了：循环导入、重构困难、插件乱摸内部状态，全是后患。

正确做法是抽一个**窄接口协议**：

```python
from typing import Protocol, Optional

class Agent: ...
class Provider: ...


class SkillHost(Protocol):
    """Skill 执行所需的宿主能力面（由 TUI App 实现）。
    窄接口解耦：skills 包不依赖 TUI 主程序。
    """

    def skill_agent(self) -> Optional[Agent]:
        """当前主 Agent；未选定 provider 时返回 None。"""
        ...

    def skill_provider(self) -> Optional[Provider]:
        """当前主 provider；fork 子 Agent 时会沿用该 provider。"""
        ...
```

### 1.2 `Protocol` 是静态鸭子类型，不用继承

宿主侧不需要 `class TuiApp(SkillHost)`，只要签名对得上，类型检查器就认：

```python
class TuiApp:
    def skill_agent(self) -> Agent | None:
        return self._active_agent

    def skill_provider(self) -> Provider | None:
        return self._active_provider

host: SkillHost = TuiApp()   # pyright / mypy 通过
```

好处很直接：`skills` 包看不到 `TuiApp`，**不存在反向依赖**，天然没有循环导入。

### 1.3 窄接口到底"窄"在哪：它同时解决两件事

这是很多人容易只记住一半的地方。窄接口的价值是**双目标**：

| 目标 | 控制什么 | 面向的问题 |
|---|---|---|
| **访问隔离（防越界）** | 能访问什么 | 插件滥用宿主内部状态、耦合细节 |
| **依赖解耦** | 依赖什么 | 循环导入、宿主不可替换、重构困难 |

> **一句话**：窄接口协议只暴露该场景下必须用到的最小能力集合，屏蔽宿主其余所有内部能力与状态，从契约层面约束调用方，防止越界访问与滥用。

原来那个 `TuiApp` 里可能有窗口、配置、会话表、其他 Agent……但类型标注为 `SkillHost` 的引用**在静态层面只能调那两个方法**，其余一概摸不到。

### 1.4 重要边界：这是静态防护，不是运行时隔离

`Protocol` 是纯类型层面的东西，运行时不校验。真要运行时也拦住越界，需要包一层代理：

```python
class SkillHostProxy:
    def __init__(self, real_host: SkillHost):
        self._real = real_host

    def skill_agent(self):
        return self._real.skill_agent()

    def skill_provider(self):
        return self._real.skill_provider()

    def __getattr__(self, name):
        raise AttributeError(f"SkillHost 不允许访问 {name}，越界访问禁止")
```

- **静态契约**：`Protocol`，零成本，覆盖正常开发路径；
- **运行时隔离**：代理对象 + `__getattr__` 兜底，适合真·第三方插件场景。

### 1.5 扩展时的三条原则

| 需求 | 做法 | 反例 |
|---|---|---|
| Skill 几乎总要同时拿 agent + provider | 合并成 `agent_context() -> AgentContext` 快照，一次调用 | 两个 getter 各调一遍 |
| Skill 需要输出日志 / 进度 | 协议里加 `notify(msg)` 之类单向回调 | 让 Skill 直接 print 或改 UI 状态 |
| Skill 想切换当前 provider | **另开**回调接口 | 在 `SkillHost` 里加 `set_xxx`，破坏只读语义 |

记住：**协议里只有 getter，没有 setter**。一旦加了写方法，"窄接口"就已经名存实亡。

---

## 二、方法委托：monkey patch 把生命周期拆出去，值不值？

### 2.1 现场

`Manager` 是个资源管理器（worktree / sandbox / 会话这类生命周期动作特别多的对象），文件很容易膨胀。于是有人把实现拆进 `create.py` / `lifecycle.py` / `sweep.py`，然后**在类定义末尾把模块级函数贴回类上**：

```python
# ────────────── 生命周期方法委托 ──────────────
# 实现在 create.py / lifecycle.py / sweep.py（模块级函数，接收 manager 实例）；
# 这些模块对 Manager 只有 TYPE_CHECKING 引用，顶层导入无循环。

from .create import create_worktree                    # noqa: E402
from .lifecycle import (                               # noqa: E402
    auto_cleanup_worktree,
    enter_worktree,
    exit_worktree,
    remove_worktree,
)
from .sweep import sweep_stale_worktrees               # noqa: E402

Manager.create = create_worktree                       # type: ignore[method-assign]
Manager.enter = enter_worktree                         # type: ignore[method-assign]
Manager.exit = exit_worktree                           # type: ignore[method-assign]
Manager.remove = remove_worktree                       # type: ignore[method-assign]
Manager.auto_cleanup = auto_cleanup_worktree           # type: ignore[method-assign]
Manager.sweep_stale = sweep_stale_worktrees            # type: ignore[method-assign]
```

注意这不是继承、不是组合、不是装饰器，而是**运行时给类对象赋函数当方法**——函数第一个参数恰好叫 `manager`，等价于 `self`。

### 2.2 好处：它确实解决了真问题

| 好处 | 说明 |
|---|---|
| **打破循环导入（最核心）** | 主文件若直接定义这些方法，就要 import 实现模块；实现模块又要 import `Manager` → 环。现在实现侧只在 `TYPE_CHECKING` 下引用 `Manager`，运行期零依赖。 |
| **文件按能力切片** | `create` / `lifecycle` / `sweep` 各管一块，`Manager` 本体只留状态和字段，不堆几百行。 |
| **调用方完全无感** | 外部照常 `await mgr.create(...)`，和普通实例方法一模一样。 |
| **可插拔潜力** | 能做条件绑定：`if config.enable_auto_sweep: Manager.sweep_stale = ...`，也方便单测里换 stub。 |

### 2.3 坏处：代价同样真实

| 坏处 | 具体表现 |
|---|---|
| **IDE / 静态感知断裂（最痛）** | 打开 `class Manager` 看不到 `create` 定义，跳转失效；只能靠 `# type: ignore[method-assign]` 硬压。改签名时类型链路容易断。 |
| **内聚性被破坏** | 阅读顺序断裂：类定义 → 一堆 import → 末尾才挂载。新人搜半天找不到实现。 |
| **导入顺序敏感** | 必须保证"类定义完 → 导入函数 → 执行绑定"。顺序一乱就 `Manager not defined` 或"实例化后方法还没挂上"的诡异 bug，pytest 并行 / 打包场景尤其容易踩。 |
| **继承下行为反直觉** | `class SubManager(Manager)` 时，父类方法要在运行时才挂上；子类重写和 MRO 都变得不直观，调试栈也难看。 |
| **切面统一拦截麻烦** | 想给所有生命周期方法统一加日志 / 锁 / 事务，只能逐个包或在赋值处 `with_log(...)`，集中管控不优雅。 |

### 2.4 四种方案横评

| 方案 | 特点 | 适用 |
|---|---|---|
| **A. 运行时 patch 绑定** | 拆文件最省事、解决环 | 短期、内部项目、接口稳定 |
| **B. Mixin** | MRO 清晰、IDE 正常、继承友好 | 依赖不复杂、方法集固定 |
| **C. 类内存根 + 转发** ⭐ | IDE 能看到声明、契约显式、无运行时 patch、同样能消环 | **长期维护 / 多人协作 / 开源首选** |
| **D. 组合（Manager 持有 lifecycle 实例）** | 能力隔离最彻底 | 接口极多；但调用姿势变成 `mgr.lifecycle.create()` |

方案 C 长这样：

```python
# manager.py
class Manager:
    async def create(self, name: str) -> "Worktree":
        return await create_worktree(self, name)

    async def enter(self) -> None:
        return await enter_worktree(self)


# create.py
from typing import TYPE_CHECKING
if TYPE_CHECKING:
    from .manager import Manager          # 只在类型检查期存在，运行期零导入

async def create_worktree(mgr: "Manager", name: str):
    ...
```

多一层薄薄转发，几乎零开销，换来 IDE 友好和契约显式——这是我认为最值得换的一笔交易。

### 2.5 结论

> monkey patch 委托的本质是**用可读性和可重构性，换循环导入的快速解法**。
> 内部玩具项目可以这么干；只要这行代码打算活过半年、或者要给别人看，**改成"类内存根转发到外部函数"**。

---

## 三、循环导入：Python 允许它，但从不给它好脸色

### 3.1 定义与第一性原理

A `import` B，B 又 `import` A，就是循环导入。Python **语法上不禁止**，所以它不总是报错——这正是它危险的地方。

先看 import 机制：

1. 检查 `sys.modules`，已存在就直接复用；
2. 不存在 → **先创建一个空的 module 对象塞进 `sys.modules` 占位**；
3. 然后**逐行执行该模块顶层代码**，把类 / 变量填进去；
4. 执行完，名字才真正可用。

经典爆炸现场：

```python
# a.py
from b import B
class A: pass

# b.py
from a import A
class B: pass
```

时序：`import a` → a 占位入表 → 执行到 `from b import B` → 加载 b → b 占位入表 → 执行 `from a import A` → **此时 a 在 `sys.modules` 里只是个空壳，`A` 还没定义** → 直接：

```
ImportError: cannot import name 'A' from 'a'
```

**一句话记住：模块先占位，后填充。占位时别的模块就已经能拿到它了。**

### 3.2 有时能跑，但只是把雷埋深了

```python
# a.py
import b                     # 只拿模块对象，不 from ... import 具体名字
def fn():
    return b.B()
class A: pass

# b.py
import a
def fn():
    return a.A()
class B: pass
```

这种写法能跑起来——因为访问 `b.B` 被推迟到函数调用时，那时两模块都已加载完毕。但它只是把**报错时机**从 import 阶段推迟到运行阶段：某个入口脚本、某条单测分支变了顺序，随时炸。

### 3.3 循环导入的六类具体伤害

| # | 问题 | 表现 |
|---|---|---|
| 1 | **随机 `ImportError`** | 高度依赖"谁先被 import"，本地能跑、CI 炸，最难复现 |
| 2 | **顶层代码半途执行** | 模块顶层有初始化（注册、连接、全局实例）时，循环加载会得到"半初始化"状态，脏数据来源 |
| 3 | **类型提示失真** | 交叉引用变成 `Any`，补全时有时无，签名校验断链 |
| 4 | **重构地狱** | 依赖锁死，抽文件 / 改包结构一动就炸，最终形成依赖蜘蛛网 |
| 5 | **栈不可读** | 报错栈是一条 import 链，不是业务逻辑，新人完全看不懂 |
| 6 | **工具链受牵连** | pydeps 依赖图乱、pyinstaller 漏收集、mypy / pylint 告警 |

### 3.4 不算危险的循环：类型侧引用

```python
# create.py
from typing import TYPE_CHECKING
if TYPE_CHECKING:
    from .manager import Manager
```

`TYPE_CHECKING` 运行时恒为 `False`，这行 import **执行期直接被跳过**，不产生任何真实依赖。只有 pyright / mypy 在做静态分析时才会读它。

这正是上一节 monkey patch 方案敢这么写的底气：**在零运行时依赖的前提下拿到类型注解**。

> 所以必须把两件事分开看：
> - **运行时真实 import（危险）** —— 参与 `sys.modules` 占位与执行；
> - **`TYPE_CHECKING` 下的类型导入（安全）** —— 纯静态，不参与运行。

### 3.5 四种解法，按推荐排序

**① 抽公共底层模块（架构最优解）**
A、B 共同依赖的类型 / 数据结构抽到 `types.py` / `base.py`，两边单向依赖它，环消失。Protocol、数据模型天然适合住在这里。

**② `if TYPE_CHECKING` 类型侧引用（最常用）**
只用于类型标注，运行期零依赖。业务层互相引用对方类时首选。

**③ 类内存根转发（前文方案 C）**
把实现放外部文件、类里写薄存根，外部文件用 `TYPE_CHECKING` 拿 `Manager` 类型。既消环又保住可读性。

**④ 函数内延迟 import**
```python
def func():
    from .manager import Manager   # 挪到调用时才加载
```
救急可以，量大了可读性崩，不适合作为常规手段。

> ❌ 不推荐：靠"只 import 模块不 import 名字"硬扛。那不是解法，是把炸弹的引信换长一点。

---

## 四、`if TYPE_CHECKING`：只给类型检查器看的 import

### 4.1 它就是一个常量，两个世界取值不同

`TYPE_CHECKING` 来自 `typing`：

| 场景 | 值 | 效果 |
|---|---|---|
| pyright / mypy / IDE 补全 | `True` | 执行里面的 import，认识类型 |
| 程序真实运行 | `False` | 整块跳过，不导入、不留依赖 |

```python
from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from .permission_upgrade import ApprovalUpgrader
```

翻译成人话：

> 我只需要 `ApprovalUpgrader` 这个名字来写**类型注解**，运行时请务必不要真的导入这个模块——避免真实依赖，也避免循环导入。

### 4.2 典型使用场景

假设当前文件要标注：

```python
def get_upgrader() -> ApprovalUpgrader: ...
```

若直接顶层 `from .permission_upgrade import ApprovalUpgrader`，程序启动 import 阶段就会加载 `permission_upgrade`；一旦那边反过来 import 当前模块 → 连环。用 `TYPE_CHECKING` 包住，问题消失：

- 运行时：分支不进，零依赖；
- 静态检查：类型器认得这个名字，补全、跳转、校验都正常。

### 4.3 唯一的硬限制：不能拿它做运行时动作

这个名字**只活在类型注解里**。下面写法运行必炸 `NameError`：

```python
if TYPE_CHECKING:
    from .permission_upgrade import ApprovalUpgrader

upgrader = ApprovalUpgrader()     # ❌ 运行时这个分支根本没执行过
```

真要构造实例，就在函数里懒导入：

```python
def make() -> ApprovalUpgrader:
    from .permission_upgrade import ApprovalUpgrader   # 运行时真实导入，此时已无环
    return ApprovalUpgrader()
```

### 4.4 推荐搭配 `from __future__ import annotations`

```python
from __future__ import annotations
from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from .manager import Manager

def f(mgr: Manager) -> None:      # 注解被存成字符串，运行时不求值
    ...
```

所有注解延迟求值（PEP 563），注解里出现未导入的名字也不会在运行时炸，类型器照样解析。Python 3.7+ 建议在内部模块统一加上。

### 4.5 常见坑清单

| 坑 | 后果 |
|---|---|
| 在 `TYPE_CHECKING` 块里拿名字做实例化 / `isinstance` | 运行期 `NameError` |
| 类型名字没加引号、又忘了 `future annotations`，且注解被运行时求值（如 `get_type_hints`） | 可能报错 |
| 把运行必需的工具函数也塞进这个块 | 运行缺名，启动即崩 |
| 以为它能"优化性能" | 它只省掉类型侧导入，业务依赖该环还是环 |

---

## 五、四问合一：一套完整的架构主线

把这四件事连起来看，其实是同一个工程矛盾的四张脸：**可扩展子模块 + 复杂宿主 = 必须严格管理边界与依赖方向。**

```
                    ┌───────────────────────────┐
                    │   TUI App / Skills Backend │
                    │  (实现 SkillHost 协议)      │
                    └────────────┬──────────────┘
                                 │ 只暴露窄接口
                    ┌────────────▼───────────────┐
                    │  SkillHost (Protocol)       │ ← 契约层：防越界 + 解耦
                    │  skill_agent / skill_provider│
                    └────────────┬───────────────┘
                                 │ 单向依赖（箭头只朝下）
                    ┌────────────▼───────────────┐
                    │   skills 包（插件式能力）     │
                    └────────────────────────────┘

    Manager（资源生命周期宿主）
        ├─ 本体：状态 / 字段 / 契约（薄）
        └─ 实现：create.py / lifecycle.py / sweep.py
              └─ 对 Manager 只做 TYPE_CHECKING 引用 → 运行期无环
```

四条约束一一对应：

1. **接口朝下窄**：子模块只见 `SkillHost`，不见宿主实现 → 防越界；
2. **依赖单向下行**：实现层对上层只走 `TYPE_CHECKING` → 没有运行时环；
3. **实现横向切片**：生命周期拆文件，但入口仍挂在类上 → 可读性靠"类内存根"保住；
4. **类型与运行分家**：`TYPE_CHECKING` 负责静态世界，真实 import 只出现在确实需要的函数内部。

---

## 六、速查表

| 问题 | 一句话答案 |
|---|---|
| 为什么用 `Protocol` | 静态鸭子类型，不用继承就能约束"你只能看到这两个方法" |
| 窄接口解决什么 | 双目标：**防越界访问**（控制能访问什么）+ **解耦**（控制依赖什么） |
| `Protocol` 能运行时隔离吗 | 不能。要运行时拦截就包一层代理 + `__getattr__` |
| monkey patch 挂方法的好处 | 最快消掉循环导入 + 文件按能力切片 + 调用方无感 |
| 代价是什么 | IDE 跳转断、内聚性差、导入顺序敏感、继承反直觉 |
| 更好的替代 | 类内薄存根转发到外部函数（同样能消环，可读性更好） |
| 循环导入为什么会报错 | 模块**先占位入 `sys.modules`、后填充内容**，占位期拿不到未定义的名字 |
| 循环导入为何"有时"能跑 | 只 `import` 模块对象、把属性访问推迟到函数调用——只是把报错推后 |
| `TYPE_CHECKING` 干什么 | 静态检查时 `True`、运行时 `False`，用来只做类型引用的 import |
| 它的硬限制 | 里面的名字不能用于运行时实例化 / `isinstance`；要真用就在函数内懒导入 |
| 消除循环导入的优先级 | 抽公共底层 → `TYPE_CHECKING` → 存根转发 → 函数内延迟 import |

---

**最后一句总结**：

> 模块先占位、后填充，所以循环导入的报错时机永远由"谁先被 import"决定；
> `TYPE_CHECKING` 把"类型世界"和"运行世界"切开，是消环的标准刀法；
> 窄接口守住了"子模块能碰什么"，`Protocol` 守住了"子模块依赖什么"；
> 而 monkey patch 方法委托，本质上是用可读性换来的速效药——能用，但别当长期方案。
