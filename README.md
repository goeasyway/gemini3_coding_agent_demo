# AI Coding Agent：用 Gemini 3 读代码、改代码、编译验证

> 把前两个 Demo 的核心能力合到一起——Function Call 循环 + 迭代验证,100 行 Python 写一个能自主改代码的 AI Coding Agent。

本项目是文章[《别急,沉下心来写自己的 AI Agent(四)》](https://mp.weixin.qq.com/s/Iqrp1Q7XPhA3FjMxpiXDcw)的配套代码,演示了一个**能读懂代码、修改代码、编译验证**的 AI Coding Agent。

## 核心思路

和 Agent Demo 完全一样的循环结构,只是工具从"查天气"换成了"读写代码文件":

```
Agent Demo (查天气):                   Coding Agent (改代码):

工具: get_weather, calculate           工具: list_files, read_file
  get_exchange_rate                       search_in_files, write_file
                  run_command

循环: LLM → 函数调用 → 执行 → 返回    循环: 完全一样
产物: 文本回答                          产物: 代码修改 + unified diff
```

**核心洞察**:AI Coding Agent 并不神秘——它就是 Agent Demo 换了一套工具。

## 5 个工具

| 工具 | 作用 | 类比 |
|------|------|------|
| `list_files` | 查看项目结构 | `find` / `ls -R` |
| `read_file` | 读取文件内容 | `cat` |
| `search_in_files` | 搜索关键词 | `grep -rn` |
| `write_file` | 写入/修改文件 | 编辑器保存 |
| `run_command` | 执行 shell 命令 | 终端 `mvn compile` |

## 流程

```
用户提需求(如:"加一个搜索接口")
  │
  ▼
┌─────────────────────────────────┐
│  调用 LLM(带 5 个工具声明)       │◄──────────────┐
└─────────┬───────────────────────┘               │
      │                                        │
    模型返回了什么?                                 │
      │                                        │
    ┌─────┴──────┐                                 │
    │             │                                 │
  文本回复    function_call                          │
  (总结完成!)  (要调用工具)                           │
      │                                 │
      ▼                                 │
        本地执行工具                              │
        (read/write/list/search/compile)         │
      │                                 │
      └── 把结果返回给模型 ──────────────┘
```

模型自己决定整个流程:先读 → 理解 → 改代码 → 编译 → 看报错 → 再改 → 再编译 → 通过 → 总结。

## 关键设计

- **先读后写**:System Prompt 要求先 `read_file` 再 `write_file`,基于现有代码修改,不是凭空生成
- **编译验证**:改完代码后 `run_command` 执行编译,像真人开发者一样:改 → 编译 → 看报错 → 再改
- **Diff 输出**:`write_file` 自动记录变更,最后生成 unified diff,可追踪、可审计
- **最小改动**:Prompt 强调只改必要部分,diff 越小越好审

## 快速开始

1. 安装依赖:

```bash
pip install google-genai python-dotenv
```

2. 设置 API Key:

```python
# 在 Notebook 中设置你的 Gemini API Key
GEMINI_API_KEY = "your-api-key"
```

3. 打开 `gemini3_coding_agent_demo.ipynb`,按顺序运行即可。

## 系列文章

本项目属于「别急,沉下心来写自己的 AI Agent」系列的第四篇,关注公众号获取更多内容:

**AI Native启示录**

<img src="images/qrcode.jpg" width="200" />
