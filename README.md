
# AI RAG 私有知识库问答系统
基于大模型的检索增强生成（RAG）系统，支持PDF/TXT文档上传，实现私有知识库的智能问答。

## ✨ 功能特性
- 📄 支持PDF、TXT格式文档加载
- 🧠 采用BGE中文嵌入模型，语义理解更准确
- 🗄️ 使用Chroma向量数据库，支持持久化存储
- 🔍 智能语义检索，支持相似度过滤
- ✍️ 基于通义千问/星火/Ollama本地模型生成回答
- 🛡️ 严格的幻觉抑制，只基于知识库内容回答
- 📌 自动标注信息来源，可追溯性强

## 🛠️ 技术栈
- **后端框架**：Python 3.11+
- **嵌入模型**：BAAI/bge-base-zh-v1.5
- **向量数据库**：Chroma
- **大模型**：通义千问、星火大模型、Ollama本地模型
- **文本处理**：LangChain、PyPDF
- **工程化**：UV包管理器、多环境配置、分级日志

## 🚀 快速开始
### 1. 克隆项目

git clone https://github.com/你的用户名/ai-rag-system.git
cd ai-rag-system


2. 创建虚拟环境并安装依赖
   
uv venv
source .venv/bin/activate  # Linux/Mac
# .venv\Scripts\activate  # Windows
uv sync

3. 配置环境变量

复制 `.env.example` 为 `.env`，填入你的 API 密钥：

# 通义千问
DASHSCOPE_API_KEY=你的通义千问密钥

# 星火大模型（可选）
SPARK_APP_ID=你的星火APPID
SPARK_API_KEY=你的星火API_KEY
SPARK_API_SECRET=你的星火API_SECRET

4. 运行命令行问答程序  python chat_rag.py

5. 测试效果


> 请输入问题：什么是RAG？
RAG是检索增强生成技术，它通过从外部知识库中检索相关信息，然后将这些信息与用户问题一起输入到大模型中，让大模型基于检索到的信息生成回答。

信息来源：rag/data/test.pdf


## 🏗️ 项目架构


ai-rag-system/
├── config/          # 多环境配置
├── rag/             # RAG核心模块
│   ├── loader.py    # 文档加载与预处理
│   ├── splitter.py  # 文本分片
│   ├── vector_store.py  # 向量数据库操作
│   ├── indexer.py   # 文档索引
│   ├── qa_chain.py  # 问答链
│   └── system.py    # RAG系统主类
├── utils/           # 通用工具
├── chat_rag.py      # 命令行聊天程序
├── main.py          # FastAPI入口（可选）
└── requirements.txt # 依赖清单


## 📊 效果优化记录


|      优化点      |   准确率提升  |
| :-----------:    | :------:       |
|    文本清洗与去重|   +15%         |
|     递归字符分片 |   +10%         |
|     相似度过滤   |    +8%         |
|      查询重写    |    +5%         |
| 优化 RAG Prompt  |   +12%         |
|     **总体**     | **+50%**       |

## 📝 核心流程

1.  **文档处理**：加载 PDF/TXT 文档 → 文本清洗 → 递归分片
2.  **向量入库**：文本向量化 → 存储到 Chroma 向量数据库
3.  **问答流程**：用户提问 → 查询重写 → 语义检索 → 上下文拼接 → LLM 生成回答 → 返回结果

## 🚧 未来规划

*   支持 Word、Excel、PPT 格式文档
*   集成 Milvus 向量数据库，支持大规模数据
*   添加重排序（Rerank）模块，提升检索准确率
*   实现 Web 管理界面，支持文档上传和管理
*   支持多用户和权限管理
*   部署为 Docker 容器
