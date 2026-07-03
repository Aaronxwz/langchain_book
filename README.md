# AI 智能体开发（LangChain + LangGraph）

## 课程简介

本课程面向具备 Python 基础语法的大学生，系统讲解使用 **LangChain** 和 **LangGraph** 构建 AI 智能体应用的核心技术。

课程内容覆盖大模型 API 调用、Prompt 工程、链式组合、工具调用、RAG 检索增强、LangGraph 状态图、多智能体系统、项目实战与部署等模块。

## 技术栈

- **开发工具**：VS Code
- **编程语言**：Python 3.12.11
- **虚拟环境**：venv
- **主要框架**：LangChain、LangGraph
- **包管理**：pip + 清华大学 TUNA 镜像源

## 环境要求

- Python 3.10 及以上版本（推荐 Python 3.12.11）
- 已安装 pip
- 具备大模型 API 访问权限（BASE_URL 和 API_KEY）

## 快速开始

1. 克隆本仓库

```bash
git clone <仓库地址>
cd AI智能体开发
```

2. 创建虚拟环境

```bash
python -m venv .venv
```

3. 激活虚拟环境

```powershell
# PowerShell
.venv\Scripts\Activate.ps1
```

4. 安装依赖

```bash
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

5. 配置环境变量

```bash
# .env 文件示例
OPENAI_BASE_URL=https://your-base-url.com/v1
OPENAI_API_KEY=sk-your-api-key
```

6. 在 VS Code 中选择 `.venv` 解释器，打开任意 `.ipynb` 课件开始学习

## 课程目录

| 序号 | 课件 | 主题 |
| --- | --- | --- |
| 01 | 开发环境搭建.ipynb | 环境准备与工具链 |
| 02 | Python环境配置.ipynb | 虚拟环境、Jupyter、依赖管理 |
| 03 | 大模型API调用.ipynb | OpenAI / Anthropic API 调用 |
| 04 | LangChain概述.ipynb | LangChain 框架介绍 |
| 05 | LLM链.ipynb | LLMChain 与 LCEL |
| 06 | Prompt模板.ipynb | PromptTemplate、ChatPromptTemplate |
| 07 | 输出解析器.ipynb | 输出解析与结构化输出 |
| 08 | 链式组合.ipynb | Runnable 与复杂链式结构 |
| 09 | 工具定义.ipynb | 自定义工具 |
| 10 | 工具调用.ipynb | 工具调用智能体 |
| 11 | 检索增强.ipynb | RAG 基本原理 |
| 12 | 向量数据库.ipynb | ChromaDB 向量存储 |
| 13 | RAG构建.ipynb | 完整 RAG 应用构建 |
| 14 | LangGraph概述.ipynb | LangGraph 状态图基础 |
| 15 | 图结构.ipynb | 节点、边与图结构 |
| 16 | 状态管理.ipynb | State 状态管理 |
| 17 | 节点与边.ipynb | 节点函数与边连接 |
| 18 | 条件边.ipynb | 条件分支与路由 |
| 19 | 循环与记忆.ipynb | 循环执行与状态持久化 |
| 20 | 多智能体架构.ipynb | 多智能体系统设计 |
| 21 | 对话代理.ipynb | 对话式智能体 |
| 22 | 任务调度.ipynb | 智能体任务调度 |
| 23 | 人机协作.ipynb | Human-in-the-loop |
| 24 | 项目实战一.ipynb | 智能客服机器人 |
| 25 | 项目实战二.ipynb | 知识库问答系统 |
| 26 | 项目实战三.ipynb | 多智能体协作应用 |
| 27 | 部署与评估.ipynb | 部署与效果评估 |
| 28 | 课程总结.ipynb | 总结与拓展 |

## 注意事项

- 每份课件都是独立的 `.ipynb` 文件，建议按顺序学习
- 运行课件前请确保虚拟环境已激活，并且 Jupyter 内核选择为 `.venv`
- 部分课件涉及大模型 API 调用，请确保已正确配置环境变量
- 课件中使用的大模型和 embedding 模型名称请根据实际情况替换

## 学习建议

1. 先完成 01-02 环境配置
2. 03-04 建立大模型和 LangChain 基础认知
3. 05-10 重点掌握链、Prompt、解析器、工具调用
4. 11-13 理解 RAG 系统构建方法
5. 14-23 学习 LangGraph 状态图与智能体编排
6. 24-28 通过项目实战巩固所学
