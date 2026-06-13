# RAG 智能客服系统

<div align="center">

基于 LangChain 和通义千问大模型的检索增强生成（RAG）智能客服系统，支持知识库管理、多轮对话和流式输出。

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![LangChain](https://img.shields.io/badge/LangChain-latest-green.svg)](https://python.langchain.com/)
[![Streamlit](https://img.shields.io/badge/Streamlit-latest-red.svg)](https://streamlit.io/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

---

## 📋 目录

- [功能特点](#-功能特点)
- [技术架构](#-技术架构)
- [快速开始](#-快速开始)
- [项目结构](#-项目结构)
- [核心模块说明](#-核心模块说明)
- [使用指南](#-使用指南)
- [配置说明](#️-配置说明)
- [应用场景](#-应用场景)
- [常见问题](#-常见问题)
- [许可证](#-许可证)

---

## ✨ 功能特点

### 🎯 核心功能

- **🤖 RAG 智能问答**：基于检索增强生成技术，结合知识库提供准确回答
- **📚 知识库管理**：支持 TXT 文件上传，自动构建向量知识库
- **💬 多轮对话**：自动记忆上下文，支持连续的对话历史
- **⚡ 流式输出**：实时响应，提升用户体验
- **🔍 智能检索**：基于语义相似度匹配相关知识片段
- **💾 持久化存储**：对话历史和知识库本地持久化保存

### 🔧 技术特性

- **去重机制**：基于 MD5 的内容去重，避免重复录入
- **智能分块**：递归字符分割，保持语义完整性
- **会话隔离**：支持多用户会话独立管理
- **元数据追踪**：记录知识来源、创建时间和操作人员

---

## 🏗️ 技术架构

### 技术栈

| 组件 | 技术选型 | 说明 |
|------|---------|------|
| **大语言模型** | 通义千问 (qwen3-max) | 阿里云 DashScope API |
| **嵌入模型** | text-embedding-v4 | 文本向量化 |
| **向量数据库** | ChromaDB | 轻量级向量存储与检索 |
| **应用框架** | LangChain | LLM 应用开发框架 |
| **Web 界面** | Streamlit | 快速构建交互式 Web 应用 |
| **编程语言** | Python 3.9+ | 主要开发语言 |

### 工作流程

**知识库构建流程：**
```
用户上传TXT文件 → 读取文本内容 → 计算MD5 → 检查是否重复 
→ 文本分块 → 向量化(embedding) → 存入ChromaDB → 记录MD5
```

**智能问答流程：**
```
用户提问 → 加载对话历史 → 向量检索相关知识 
→ 组装提示词(context + history + question) 
→ 调用通义千问API → 流式返回结果 → 保存对话历史
```

---

## 🚀 快速开始

### 前置要求

- Python 3.9 或更高版本
- 阿里云 DashScope API Key（[申请地址](https://dashscope.console.aliyun.com/)）

### 安装步骤

#### 1. 克隆项目

```bash
git clone <repository-url>
cd rag-chatbot-main
```

#### 2. 安装依赖

```bash
pip install langchain langchain-community langchain-chroma streamlit dashscope
```

#### 3. 配置 API Key

**Windows (PowerShell):**
```powershell
$env:DASHSCOPE_API_KEY="your_api_key_here"
```

**Windows (CMD):**
```cmd
set DASHSCOPE_API_KEY=your_api_key_here
```

**Linux/Mac:**
```bash
export DASHSCOPE_API_KEY="your_api_key_here"
```

> 💡 **提示**：建议将 API Key 添加到系统环境变量中，避免每次启动都需要设置。

#### 4. 启动服务

本项目包含两个独立的 Streamlit 应用：

**方式一：先构建知识库，再进行问答（推荐）**

终端 1 - 启动知识库管理服务：
```bash
streamlit run app_file_uploader.py --server.port 8501
```

终端 2 - 启动智能客服问答服务：
```bash
streamlit run app_qa.py --server.port 8502
```

**方式二：直接使用预置知识库**

如果 `data/` 目录下已有知识文件，可直接启动问答服务：
```bash
streamlit run app_qa.py
```

### 访问应用

- **知识库管理**: http://localhost:8501
- **智能客服问答**: http://localhost:8502

---

## 📁 项目结构

```
rag-chatbot-main/
│
├── 📄 app_qa.py                  # 智能客服问答界面
│   └── Streamlit UI + RagService 集成
│
├── 📄 app_file_uploader.py       # 知识库文件上传界面
│   └── Streamlit UI + KnowledgeBaseService 集成
│
├── 📄 rag.py                     # RAG 核心服务
│   ├── RagService 类
│   ├── 提示词模板配置
│   ├── 检索链构建
│   └── 对话历史管理
│
├── 📄 knowledge_base.py          # 知识库管理服务
│   ├── KnowledgeBaseService 类
│   ├── 文本上传与分块
│   ├── MD5 去重机制
│   └── 向量化存储
│
├── 📄 vector_stores.py           # 向量存储服务
│   ├── VectorStoreService 类
│   ├── ChromaDB 初始化
│   └── 检索器封装
│
├── 📄 file_history_store.py      # 对话历史存储
│   ├── FileChatMessageHistory 类
│   ├── 会话管理
│   └── JSON 文件持久化
│
├── 📄 config_data.py             # 全局配置文件
│   ├── 模型配置
│   ├── 向量库配置
│   └── 文本分割参数
│
├── 📂 data/                      # 示例知识文件目录
│   ├── 尺码推荐.txt              # 服装尺码推荐规则
│   ├── 洗涤养护.txt              # 衣物洗涤保养说明
│   └── 颜色选择.txt              # 颜色搭配建议
│
├── 📂 chroma_db/                 # ChromaDB 向量数据库（自动生成）
│   └── 持久化存储的向量索引
│
├── 📂 chat_history/              # 对话历史记录（自动生成）
│   └── 以 session_id 命名的 JSON 文件
│
├── 📄 md5.txt                    # 已处理内容的 MD5 记录
│
├── 📄 .gitignore                 # Git 忽略配置
│
└── 📄 LICENSE                    # 开源许可证
```

---

## 🔍 核心模块说明

### 1. RAG 服务 (`rag.py`)

**核心类**: `RagService`

**主要功能**:
- 构建完整的 RAG 检索增强生成链
- 整合向量检索、提示词工程、LLM 调用
- 管理多轮对话历史

**提示词模板**:
```python
ChatPromptTemplate([
    ("system", "以我提供的已知参考资料为主，简洁和专业地回答用户问题。参考资料: {context}。"),
    ("system", "并且我提供用户的对话历史记录如下: "),
    MessagesPlaceholder("history"),
    ("human", "请回答用户提问: {input}")
])
```

### 2. 知识库服务 (`knowledge_base.py`)

**核心类**: `KnowledgeBaseService`

**主要功能**:
- TXT 文件内容读取与处理
- MD5 去重校验
- 智能文本分块
- 向量化并存储到 ChromaDB

**文本分块策略**:
- 阈值：超过 1000 字符才进行分块
- 分块大小：1000 字符
- 重叠区域：100 字符（保持上下文连贯性）
- 分隔符优先级：`\n\n` > `\n` > `。` > `！` > `？` > `.` > `!` > `?` > ` ` > `""`

### 3. 向量存储服务 (`vector_stores.py`)

**核心类**: `VectorStoreService`

**主要功能**:
- ChromaDB 向量数据库初始化
- 提供检索器接口

**检索配置**:
- 检索数量：`k=1`（可通过 `config.similarity_threshold` 调整）
- 相似度度量：默认余弦相似度

### 4. 对话历史存储 (`file_history_store.py`)

**核心类**: `FileChatMessageHistory`

**主要功能**:
- 基于文件的会话历史持久化
- 支持多会话隔离（通过 session_id）
- LangChain 标准接口实现

**存储格式**:
- 路径：`./chat_history/{session_id}`
- 格式：JSON（使用 `message_to_dict` 序列化）

### 5. 配置管理 (`config_data.py`)

**集中管理所有配置参数**:

```python
# 向量数据库配置
collection_name = "rag"
persist_directory = "./chroma_db"

# 文本分割配置
chunk_size = 1000
chunk_overlap = 100
separators = ["\n\n", "\n", "。", "！", "？", ".", "!", "?", " ", ""]
max_split_char_number = 1000

# 检索配置
similarity_threshold = 1  # 每次检索返回的文档数量

# 模型配置
embedding_model_name = "text-embedding-v4"
chat_model_name = "qwen3-max"

# 会话配置
config_session_id = {"configurable": {"session_id": "user_001"}}
```

---

## 📖 使用指南

### 场景一：构建服装客服知识库

#### 步骤 1：准备知识文件

在 `data/` 目录下创建 TXT 文件，例如：

**尺码推荐.txt**:
```
身高：155-165cm， 体重：75-95 斤，建议尺码S。
身高：160-170cm， 体重：90-115斤，建议尺码M。
身高：165-175cm， 体重：115-135斤，建议尺码L。
...
```

**洗涤养护.txt**:
```
棉质衣物：建议使用30℃以下温水手洗，避免暴晒。
丝绸衣物：需干洗或使用专用洗涤剂，不可拧干。
...
```

#### 步骤 2：上传知识文件

1. 启动知识库管理服务：
   ```bash
   streamlit run app_file_uploader.py
   ```

2. 浏览器打开 http://localhost:8501

3. 点击"请上传TXT文件"按钮，选择要上传的文件

4. 等待处理完成，看到 `[成功]内容已经成功载入向量库` 提示

#### 步骤 3：开始智能问答

1. 启动问答服务：
   ```bash
   streamlit run app_qa.py
   ```

2. 浏览器打开 http://localhost:8502

3. 输入问题，例如：
   - "我身高170，体重130斤，穿什么尺码？"
   - "白色衣服怎么清洗？"
   - "黑皮肤适合穿什么颜色？"

4. AI 会基于知识库内容给出专业回答

### 场景二：自定义领域客服

您可以将项目应用于任何领域，只需替换知识文件：

**示例领域**:
- 📚 教育咨询（课程介绍、报名流程）
- 🏥 医疗健康（常见病症、用药指导）
- 💼 人力资源（公司政策、福利待遇）
- 🏦 金融服务（产品介绍、办理流程）
- 🎮 游戏客服（游戏攻略、常见问题）

**操作步骤**:
1. 整理领域知识为 TXT 格式
2. 通过 `app_file_uploader.py` 上传
3. 在 `app_qa.py` 中进行问答测试

### 高级用法

#### 修改会话 ID

编辑 `rag.py` 第 69-71 行：
```python
config_session_id = {
    "configurable": {"session_id": "custom_user_id"}
}
```

#### 调整检索文档数量

编辑 `config_data.py` 第 15 行：
```python
similarity_threshold = 3  # 改为返回3个相关文档
```

#### 自定义提示词模板

编辑 `rag.py` 第 18-26 行，修改系统提示词：
```python
self.prompt_template = ChatPromptTemplate([
    ("system", "你是一位专业的{domain}顾问，请基于参考资料回答问题..."),
    # ... 其他配置
])
```

---

## ⚙️ 配置说明

### 模型配置

| 参数 | 默认值 | 说明 | 可选项 |
|------|--------|------|--------|
| `embedding_model_name` | `text-embedding-v4` | 文本嵌入模型 | 阿里云 DashScope 支持的嵌入模型 |
| `chat_model_name` | `qwen3-max` | 对话生成模型 | qwen-turbo, qwen-plus, qwen-max 等 |

### 向量数据库配置

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `collection_name` | `rag` | ChromaDB 集合名称 |
| `persist_directory` | `./chroma_db` | 向量库持久化路径 |

### 文本分割配置

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `chunk_size` | 1000 | 每个文本块的最大字符数 |
| `chunk_overlap` | 100 | 相邻文本块的重叠字符数 |
| `max_split_char_number` | 1000 | 超过此长度才进行分块 |
| `separators` | 见下方 | 分隔符优先级列表 |

**分隔符说明**:
```python
separators = [
    "\n\n",   # 段落分隔（优先保持段落完整）
    "\n",     # 换行符
    "。", "！", "？",  # 中文标点
    ".", "!", "?",     # 英文标点
    " ",      # 空格
    ""        # 字符级别（最后手段）
]
```

### 检索配置

| 参数 | 默认值 | 说明 | 建议 |
|------|--------|------|------|
| `similarity_threshold` | 1 | 每次检索返回的文档数量 | 根据知识密度调整为 3-5 |

---

## 💡 应用场景

### ✅ 适用场景

1. **电商客服**：商品咨询、尺码推荐、售后服务
2. **企业内部问答**：规章制度、流程指引、FAQ
3. **教育辅导**：课程答疑、知识点查询
4. **技术支持**：产品使用说明、故障排查
5. **医疗咨询**：常见病症解答、健康建议
6. **法律咨询**：法规查询、案例参考

### ⚠️ 注意事项

1. **知识文件格式**：目前仅支持 `.txt` 格式，编码需为 UTF-8
2. **内容质量**：答案准确性高度依赖知识库内容的质量和完整性
3. **API 费用**：使用阿里云 DashScope API 会产生费用，请注意控制用量
4. **并发限制**：Streamlit 单实例不适合高并发场景，生产环境需额外部署
5. **数据安全**：敏感信息请勿直接存入知识库，建议加密处理

---

## ❓ 常见问题

### Q1: 如何获取 DashScope API Key？

**A**: 
1. 访问 [阿里云 DashScope 控制台](https://dashscope.console.aliyun.com/)
2. 注册/登录阿里云账号
3. 开通 DashScope 服务
4. 在 API-KEY 管理页面创建密钥

### Q2: 上传文件后提示"内容已经存在知识库中"？

**A**: 系统使用 MD5 进行内容去重。如果看到此提示，说明：
- 该文件内容之前已上传过
- 如需重新上传，可删除 `md5.txt` 中的对应记录

### Q3: 为什么 AI 回答与知识库内容不符？

**A**: 可能原因：
1. 检索到的相关文档不够准确，尝试增加 `similarity_threshold`
2. 提示词模板需要优化，加强"基于参考资料"的约束
3. 知识库内容本身不够清晰或存在冲突

### Q4: 如何清空所有知识库？

**A**: 
1. 删除 `chroma_db/` 文件夹
2. 清空 `md5.txt` 文件内容
3. 重启服务后重新上传

### Q5: 如何清除对话历史？

**A**: 
1. 删除 `chat_history/` 文件夹下的对应会话文件
2. 或在代码中调用 `FileChatMessageHistory.clear()` 方法

### Q6: 支持中文以外的语言吗？

**A**: 
- 理论上支持任何语言，但需要：
  1. 使用对应语言的嵌入模型
  2. 调整文本分割的分隔符
  3. 确保 TXT 文件编码正确

### Q7: 如何部署到生产环境？

**A**: 建议方案：
1. 使用 Docker 容器化部署
2. 配置 Nginx 反向代理
3. 使用 PostgreSQL + pgvector 替代 ChromaDB
4. 添加用户认证和权限管理
5. 启用 HTTPS 加密传输

---

## 🛠️ 开发与扩展

### 添加新的文件格式支持

修改 `app_file_uploader.py`，在 `st.file_uploader` 中添加新类型：

```python
uploader_file = st.file_uploader(
    "请上传文件",
    ["txt", "pdf", "docx"],  # 添加新格式
    False
)
```

然后添加对应的解析逻辑。

### 自定义嵌入模型

编辑 `config_data.py`：

```python
# 使用其他嵌入模型
embedding_model_name = "text-embedding-v3"

# 或使用本地模型
from langchain_community.embeddings import HuggingFaceEmbeddings
embedding = HuggingFaceEmbeddings(model_name="BAAI/bge-large-zh")
```

### 添加日志记录

在关键模块中添加 logging：

```python
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

logger.info(f"上传文件: {filename}, 大小: {len(data)} 字符")
```

---

## 📊 性能优化建议

1. **批量上传优化**：修改 `app_file_uploader.py` 支持多文件同时上传
2. **缓存机制**：对频繁检索的问题建立缓存
3. **异步处理**：使用 asyncio 提升并发能力
4. **索引优化**：定期重建向量索引，清理无效数据
5. **模型选择**：根据场景选择合适的模型（速度 vs 质量）

---

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

---

## 📄 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件

---

## 🙏 致谢

- [LangChain](https://python.langchain.com/) - LLM 应用开发框架
- [Streamlit](https://streamlit.io/) - 快速构建 Web 应用
- [ChromaDB](https://www.trychroma.com/) - 向量数据库
- [阿里云 DashScope](https://dashscope.aliyun.com/) - 通义千问大模型 API

---

## 📞 联系方式

如有问题或建议，欢迎通过以下方式联系：

- 📧 Email: [your-email@example.com]
- 💬 Issues: [GitHub Issues](your-repo/issues)

---

<div align="center">

**⭐ 如果这个项目对您有帮助，请给一个 Star！**

Made with ❤️ by Your Name

</div>


