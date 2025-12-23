# IDdisk - 去中心化文件存储应用

IDdisk 是一个基于 MetaID 协议的去中心化文件存储应用，允许用户将文件永久存储在区块链上。

## 功能特性

- ✅ **文件上传**: 支持拖拽上传和点击选择，支持多文件上传
- ✅ **文件管理**: 查看、下载已上传的文件
- ✅ **区块链存储**: 文件永久存储在区块链上，不可篡改
- ✅ **MetaID 集成**: 使用 MetaID 钱包进行身份验证和交易签名
- ✅ **现代化 UI**: 美观易用的用户界面

## 技术栈

- Vue 3 (Composition API)
- Pinia (状态管理)
- Tailwind CSS (样式)
- MetaID JS SDK (区块链交互)
- Metalet Wallet (钱包连接)

## 使用方法

### 1. 打开应用

直接在浏览器中打开 `index.html` 文件，或使用本地服务器：

```bash
# 使用 Python
python -m http.server 8000

# 使用 Node.js
npx serve .
```

### 2. 连接钱包

1. 点击右上角的 "Connect Wallet" 按钮
2. 选择 Metalet 钱包
3. 授权应用访问您的钱包

### 3. 上传文件

1. 点击上传区域或拖拽文件到上传区域
2. 选择要上传的文件（单个文件最大 10MB）
3. 点击 "上传到区块链" 按钮
4. 确认交易并支付手续费

### 4. 管理文件

- **查看文件列表**: 在 "我的文件" 区域查看所有已上传的文件
- **下载文件**: 点击文件行的下载按钮
- **查看文件**: 点击查看按钮在新标签页中打开文件
- **刷新列表**: 点击刷新按钮更新文件列表

## 文件限制

- 单个文件最大: 10MB
- 支持的文件类型: 所有类型（图片、视频、文档、压缩包等）

## 部署

### 本地部署

1. 将所有文件上传到 Web 服务器
2. 确保服务器支持 CORS
3. 访问 `index.html`

### MetaWeb 部署

1. 将整个项目目录打包为 ZIP 文件
2. 上传到 MetaWeb 平台
3. 应用将自动部署并可通过 MetaWeb 访问

## 开发

### 项目结构

```
IDdisk/
├── index.html          # 主应用文件
├── src/                # 依赖库
│   ├── vue.js         # Vue 3
│   ├── pinia.js       # Pinia
│   ├── metaid.js      # MetaID SDK
│   └── ...
└── README.md          # 说明文档
```

### 自定义配置

在 `index.html` 中可以修改以下常量：

```javascript
const CONSTANTS = {
    NETWORK: 'livenet',  // 网络: 'livenet' 或 'testnet'
    MAN_BASE_URL: 'https://man.metaid.io',
    // ...
};
```

## 注意事项

1. **手续费**: 上传文件需要支付区块链交易手续费
2. **网络选择**: 建议在测试网先测试，确认无误后再切换到主网
3. **文件大小**: 大文件会消耗更多手续费，建议压缩后再上传
4. **钱包安全**: 请妥善保管您的钱包私钥，不要泄露给他人

## 协议

IDdisk 使用 MetaID 协议的 `/file` 路径存储文件，所有文件数据都存储在区块链上，确保永久性和不可篡改性。

## 许可证

MIT License

## 支持

如有问题或建议，请访问：
- MetaID 官方文档: https://docs.metaid.io
- MetaID GitHub: https://github.com/metaid-developers








