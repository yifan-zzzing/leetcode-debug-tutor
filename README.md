# LeetCode Debug Tutor

一个面向中文学习者的 Codex Skill，用耐心、可追踪的方式讲解 LeetCode 与面试算法题。它不会只给出标准答案，而是根据你的当前理解程度，在代码纠错、逐步引导、完整讲解和交互式调试之间选择合适的方式。

## 主要能力

- 精确 review 你提交的代码，指出语法、逻辑、边界与复杂度问题。
- 通过一次一个问题的方式，引导你从暴力解法推导到优化解法。
- 解释变量、语句、数据结构和算法选择背后的原因。
- 使用具体输入逐步追踪变量、容器和指针的变化。
- 在支持可视化工具时生成“下一步 / 上一步 / 重置”式交互调试器。
- 总结时间复杂度、空间复杂度、常见错误和复习记忆点。

默认使用 Python；你也可以在提问时指定其他语言。

## 仓库结构

```text
leetcode-debug-tutor/
├── SKILL.md                         # Skill 的触发条件与完整教学流程
├── README.md                        # 安装、使用说明与输出示例
├── assets/
│   ├── interactive-debugger-demo.gif       # README 动态预览
│   ├── interactive-debugger-demo.mp4       # 1080p 完整演示视频
│   └── interactive-debugger-preview.jpg    # 静态封面
├── agents/
│   └── openai.yaml                 # Codex 中的展示名称与默认提示词
└── references/
    └── response-template.md        # 完整讲解的回答模板
```

## 安装

将仓库克隆到 Codex 的个人 Skills 目录：

```bash
git clone https://github.com/yifan-zzzing/leetcode-debug-tutor.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/leetcode-debug-tutor"
```

如果已经安装，可以这样更新：

```bash
git -C "${CODEX_HOME:-$HOME/.codex}/skills/leetcode-debug-tutor" pull
```

安装后重新打开 Codex，或刷新 Skills 列表。

## 怎么使用

### 1. 显式调用

在问题中写出 Skill 名称：

```text
使用 $leetcode-debug-tutor 讲解力扣 560，请先向我提问，不要直接给答案。
```

```text
使用 $leetcode-debug-tutor review 下面这段代码，先指出我的思路哪里有问题：

class Solution:
    def twoSum(self, nums, target):
        ...
```

### 2. 直接描述需求

当问题与 Skill 的描述匹配时，Codex 也可以自动启用它：

```text
我完全没理解力扣 20 的栈思路，请用具体输入一步一步带我推导。
```

```text
给我做一个能点“下一步”的网页，演示前缀和字典里的值如何变化。
```

## 回答模式

Skill 会根据问题选择四种模式之一：

1. **代码 review**：保留你的原始思路，优先解释当前代码具体错在哪里。
2. **聚焦答疑**：只回答当前卡住的概念或某一行代码。
3. **互动推导**：每轮只问一个关键问题，等你回答后继续。
4. **完整讲解**：从题意、暴力思路一路讲到优化代码、调试过程和复杂度。

完整讲解通常包含：

1. 一句话题意
2. 具体示例
3. 暴力解法及瓶颈
4. 优化推导
5. 完整代码
6. 代码逐行说明
7. 边界情况
8. 时间与空间复杂度
9. 复习记忆句

## 输出示例

### 输入

```text
使用 $leetcode-debug-tutor 讲解力扣 217：存在重复元素。我写的是：

class Solution:
    def containsDuplicate(self, nums: List[int]) -> bool:
        dic = {}
        for item in nums:
            if item in dic:
                return True
            dic[item] = 1
        return False

这是不是哈希解法？
```

### 输出节选

你的写法是正确的哈希表解法。这里的字典只用来记录“某个数是否出现过”，并没有使用 value，因此用集合会更直接。

```python
class Solution:
    def containsDuplicate(self, nums: List[int]) -> bool:
        seen = set()

        for num in nums:
            if num in seen:
                return True
            seen.add(num)

        return False
```

以 `nums = [1, 2, 3, 1]` 为例：

| 当前 `num` | 检查前的 `seen` | 是否已出现 | 操作 |
|---|---|---|---|
| 1 | `{}` | 否 | 加入 1 |
| 2 | `{1}` | 否 | 加入 2 |
| 3 | `{1, 2}` | 否 | 加入 3 |
| 1 | `{1, 2, 3}` | 是 | 返回 `True` |

- 时间复杂度：平均 `O(n)`，数组只遍历一次。
- 空间复杂度：`O(n)`，最坏情况下所有元素都不同。
- 记忆句：**一边遍历，一边问集合“这个值以前来过吗？”**

## 交互式调试器

当你要求“像 debug 一样演示”时，Skill 会优先生成一个内嵌的交互式调试器，通常包含：

- 当前执行代码行高亮
- 当前索引、变量和容器状态
- 本步判断、修改及其原因
- 上一步、下一步、重置
- 自定义输入与重新运行

如果当前环境不能生成交互界面，则自动降级为逐步追踪表，不影响核心讲解。

### 实际演示：力扣 217

下面以 `nums = [1, 2, 3, 1]` 为例，展示每次点击“下一步”后，当前代码行、`i`、`num`、`seen` 和判断结果如何变化。最后一次遍历发现 `1` 已存在于集合中，因此返回 `True`。

[![力扣 217 交互式调试器演示](assets/interactive-debugger-demo.gif)](assets/interactive-debugger-demo.mp4)

点击上方动态预览可打开 [1080p MP4 完整演示](assets/interactive-debugger-demo.mp4)。

## 教学原则

- 先定位你真正卡住的地方，再决定讲解深度。
- 不把“看懂答案”等同于“能独立写出答案”。
- 互动模式下不提前泄露后续答案。
- 对代码问题给出可运行的修正版，并用具体输入验证。
- 结束时留下可以复习的模式总结，而不只是一份代码。
