
# ZY Code

![ZY Code Screenshot](./docs/assets/zycode-screenshot.png)

ZY Code 是一个命令行 AI 自动化工具，针对 Qwen3-Coder / kimi-k2 模型进行了优化，提供了增强的解析器支持和工具支持。并提供了一个强大的高级软件研发助手工作流。

本项目由 [深圳展映科技](http://zyinfo.pro) 提供功能增强、改进。

> 如果您在中国大陆，ModelScope 提供 2000 次免费 API 调用。

## 主要功能

- **代码理解与编辑** - 超越传统上下文窗口限制，查询和编辑大型代码库
- **工作流自动化** - 自动化操作任务，如处理拉取请求和复杂的 rebase
- **增强的解析器** - 专为 Qwen-Coder 模型优化的适配解析器

## 使用示例

### 探索代码库

```sh
cd 您的项目/
zycode
> 描述该系统架构的主要部分
```

### 代码开发

```sh
> 重构此函数以提高可读性和性能
```


## 快速入门

### 先决条件

确保您已安装 [Node.js 20](https://nodejs.org/en/download) 或更高版本。

或下载 [一键安装的 bat 文件](./install_zycode.bat) ，点击右键，使用管理员身份安装。

推荐再安装 [python](https://www.python.org/downloads/), [git](https://git-scm.com/) , [cygwin64](https://www.cygwin.com/install.html) 获得更好的体验。

### windows 下，安装npm 后，手动安装 本工具：
```bash
npm install -g @zytech/zycode
zycode --version
```

或：`npm install --force -g @zytech/zycode`

或linux环境下手动安装：
```bash
curl -qL https://www.npmjs.com/install.sh | sh
```

然后从任何地方运行（建议你进入到你的项目目录，然后shift+鼠标右键，选择命令行）：

```bash
zycode
```

### API 配置

设置您的 Qwen API 密钥 (在 ZY Code 项目中，您也可以在 `.env` 文件中设置您的 API 密钥)。`.env` 文件应放置在您当前项目的根目录中。

> ⚠️ **说明：** <br>
> **如果您在中国大陆，请访问 https://platform.moonshot.cn/console/account 或 https://bailian.console.aliyun.com/ 或 https://modelscope.cn/docs/model-service/API-Inference/intro 申请您的 API 密钥** <br>
> **如果您不在中国大陆，请访问 https://modelstudio.console.alibabacloud.com/ 申请您的 API 密钥**

如果您在中国大陆，ModelScope 每天提供 2000 次免费模型推理 API 调用 （编辑 运行 zycode.bat)：

```bash
export OPENAI_API_KEY="您的_API_密钥"
export OPENAI_BASE_URL="https://api-inference.modelscope.cn/v1"
export OPENAI_MODEL="Qwen/Qwen3-Coder-480B-A35B-Instruct"
```

或者您可以通过阿里云百炼平台使用 Qwen3-Coder。

```bash
export OPENAI_API_KEY="您的_API_密钥"
export OPENAI_BASE_URL="https://dashscope.aliyuncs.com/compatible-mode/v1"
export OPENAI_MODEL="qwen3-coder-plus"
```

If you are not in mainland China, you can use Qwen3-Coder through the Alibaba Cloud modelstuido platform.

如果您不在中国大陆，您可以通过阿里云 modelstuido 平台使用 Qwen3-Coder。

```bash
export OPENAI_API_KEY="您的_API_密钥"
export OPENAI_BASE_URL="https://dashscope-intl.aliyuncs.com/compatible-mode/v1"
export OPENAI_MODEL="qwen3-coder-plus"
```

## 使用示例

### 探索代码库

```sh
cd 您的项目/
zycode
> 描述该系统架构的主要部分
```

### 代码开发

```sh
> 重构此函数以提高可读性和性能
```

### 自动化工作流

```sh
> 分析过去 7 天的 git 提交，按功能和团队成员分组
```

```sh
> 将此目录中的所有图像转换为 PNG 格式
```

## 热门任务

### 理解新代码库

```text
> 核心业务逻辑组件是什么？
> 有哪些安全机制？
> 数据流是如何工作的？
```

### 代码重构与优化

```text
> 该模块的哪些部分可以优化？
> 帮我重构这个类以遵循更好的设计模式
> 添加适当的错误处理和日志记录
```

### 文档与测试

```text
> 为此函数生成全面的 JSDoc 注释
> 为此组件编写单元测试
> 创建 API 文档
```

## 基准测试结果

### Terminal-Bench

| 工具 | 模型 | 准确率 |
| --- | --- | --- |
| ZYCode | Qwen3-Coder-480A35 | 37.5 |

## 项目结构

```
zycode/
├── packages/           # 核心包
├── docs/              # 文档
├── examples/          # 示例代码
└── tests/            # 测试文件
```

## 故障排除

如果您遇到问题，请查看[故障排除指南](docs/troubleshooting.md)。

## 许可证

[LICENSE](./LICENSE)

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=youkpan/zycode&type=Date)](https://www.star-history.com/#youkpan/zycode&Date)
