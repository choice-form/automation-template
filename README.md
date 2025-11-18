# Automation Templates

社区贡献的工作流模板仓库。

## 📂 仓库结构

```
automation-templates/
├── official/           # 官方模板
│   └── example/
│       ├── template.json
│       ├── preview.png
│       └── README.md
├── community/          # 社区贡献模板
│   └── username-template-name/
│       ├── template.json
│       ├── preview.png
│       └── README.md
└── .github/
    └── workflows/
        └── build-registry.yml
```

## 🎨 如何贡献模板

### 方式一：应用内提交（推荐）

1. 在 Flow Editor 中创建你的工作流
2. 点击右上角"分享到社区"按钮
3. 填写模板信息（名称、描述、分类等）
4. 点击提交，系统会自动创建 Pull Request
5. 等待审核通过后，你的模板会自动出现在 Explore 页面！

### 方式二：手动提交

#### 1. 准备你的模板文件

在 Flow Editor 中：
- 点击"导出"→"导出为模板"
- 下载 `template.json` 文件
- 截取工作流预览图，保存为 `preview.png`（推荐 800x400px）

#### 2. Fork 并克隆仓库

```bash
# Fork 这个仓库到你的 GitHub 账号

# 克隆你 fork 的仓库
git clone https://github.com/YOUR_USERNAME/automation-template.git
cd automation-template

# 创建新分支
git checkout -b add-my-template
```

#### 3. 添加你的模板

```bash
# 创建模板目录（格式：用户名-模板名）
mkdir -p community/yourusername-template-name

# 复制文件
cp ~/Downloads/template.json community/yourusername-template-name/
cp ~/Downloads/preview.png community/yourusername-template-name/
```

#### 4. 创建 README（可选）

在 `community/yourusername-template-name/README.md` 中添加：

```markdown
# 模板名称

模板描述

## 使用场景

- 场景1
- 场景2

## 包含的节点

- 节点1
- 节点2
```

#### 5. 提交并创建 PR

```bash
git add .
git commit -m "feat: add my awesome template"
git push origin add-my-template
```

然后在 GitHub 上创建 Pull Request。

## 📋 模板规范

### template.json 结构

```json
{
  "id": "username-template-name",
  "name": "模板显示名称",
  "description": "模板描述",
  "version": "1.0.0",
  
  "author": {
    "name": "作者名",
    "github": "github用户名",
    "avatar": "头像URL"
  },
  
  "category": "data_automation",
  "subCategory": "Data Processing",
  "difficulty": "beginner",
  "complexity": "simple",
  "tags": ["tag1", "tag2"],
  "industry": ["行业1"],
  "useCase": ["用例1"],
  
  "isPopular": false,
  "isFeatured": false,
  
  "metadata": {
    "createdAt": "2024-01-01T00:00:00Z",
    "updatedAt": "2024-01-01T00:00:00Z",
    "downloads": 0,
    "rating": 0,
    "reviews": 0
  },
  
  "stats": {
    "usageCount": 0,
    "successfulInstalls": 0
  },
  
  "config": {
    "compatibility": {
      "minVersion": "1.0.0"
    },
    "requiredCredentials": [],
    "parameters": {}
  },
  
  "workflow": {
    "id": "workflow_id",
    "name": "工作流名称",
    "version": "1.0.0",
    "nodes": [...],
    "connections": [...],
    "groups": [],
    "settings": {
      "errorHandling": "stopOnError",
      "retryAttempts": 3,
      "timeout": 300,
      "timezone": "UTC"
    }
  }
}
```

### 命名规范

- **模板 ID**: 使用小写字母、数字和连字符，格式：`用户名-模板名`
  - ✅ `johndoe-crm-sync`
  - ❌ `JohnDoe_CRM_Sync`

- **目录名**: 与模板 ID 保持一致
  - `community/johndoe-crm-sync/`

### 文件要求

- ✅ `template.json` - 必需，模板数据
- ✅ `preview.png` - 必需，预览图（推荐 800x400px，<500KB）
- ⭕ `README.md` - 可选，详细说明

### 分类选项

- `data_automation` - 数据自动化
- `business_process` - 业务流程
- `api_integration` - API 集成
- `ai_processing` - AI 处理
- `scheduled_tasks` - 定时任务

### 难度级别

- `beginner` - 初级：新手友好，配置简单
- `intermediate` - 中级：需要一定经验
- `advanced` - 高级：复杂配置，高级特性

## ⚠️ 注意事项

### 安全检查

提交前请确保：

- ❌ 不包含 API Keys、Token、密码等敏感信息
- ❌ 不包含个人隐私数据
- ❌ 不包含商业机密信息
- ✅ 所有凭据使用参数占位符

### 质量要求

- ✅ 工作流已测试可运行
- ✅ 节点配置完整正确
- ✅ 描述清晰准确
- ✅ 预览图清晰美观

## 🔄 审核流程

1. **提交 PR** - 创建 Pull Request
2. **自动验证** - GitHub Actions 自动检查
   - JSON 格式正确性
   - 必需文件完整性
   - 敏感信息扫描
   - 图片尺寸和大小
3. **人工审核** - 维护者审核
   - 代码质量
   - 功能性
   - 用户体验
4. **合并发布** - 审核通过后合并
5. **自动构建** - 生成 registry.json
6. **即时可用** - 用户可在 Explore 看到

通常审核时间：1-3 个工作日

## 📞 获取帮助

- 💬 [GitHub Discussions](https://github.com/choice-form/automation-template/discussions) - 提问和讨论
- 🐛 [Issues](https://github.com/choice-form/automation-template/issues) - 报告问题
- 📧 Email: support@choiceform.com

## 📄 许可证

MIT License - 你提交的模板将采用 MIT 许可证发布

---

感谢你的贡献！🎉

