---
name: feishu-reader
description: |
  飞书文档读取技能，打通文档→创作→排版全流程，知识无缝流转，效率再上台阶。
  适用场景：飞书文档内容提取、飞书知识库读取、飞书多维表格处理、
  飞书内容转公众号/小红书。
  触发词：飞书文档、读取飞书、飞书知识库、飞书内容、飞书多维表格、
  飞书转内容、飞书API、Lark文档。
---

# 飞书文档读取 Skill（feishu-reader）

## 概述

通过飞书开放平台 API，实现对飞书文档、知识库、多维表格的内容读取，将飞书中的知识资产无缝转化为可创作的内容素材。

## 前置配置

### 方式 A：个人访问令牌（最简单）

1. 访问 [飞书开放平台](https://open.feishu.cn)
2. 进入「我的应用」→ 创建自建应用
3. 获取 App ID 和 App Secret
4. 申请所需权限（见下方权限清单）

**所需权限**：
```
docs:doc:readonly         # 读取文档
wiki:wiki:readonly        # 读取知识库  
base:record:retrieve      # 读取多维表格
drive:drive:readonly      # 读取文件信息
```

### 方式 B：用户授权（OAuth）

适合需要读取他人文档的场景，通过 OAuth 2.0 获取用户授权。

## 核心 API 使用

### 读取飞书文档

```python
import requests

def get_feishu_doc(doc_token: str, access_token: str) -> dict:
    """
    读取飞书文档内容
    
    Args:
        doc_token: 文档 token（从 URL 中获取）
        access_token: 应用访问令牌
    
    Returns:
        文档内容字典
    """
    url = f"https://open.feishu.cn/open-apis/docx/v1/documents/{doc_token}/raw_content"
    headers = {
        "Authorization": f"Bearer {access_token}",
        "Content-Type": "application/json"
    }
    
    response = requests.get(url, headers=headers)
    return response.json()

# 示例调用
content = get_feishu_doc("doccnxxxxxx", "t-xxxxxxxxx")
print(content["data"]["content"])
```

### 读取飞书知识库

```python
def get_wiki_content(space_id: str, node_token: str, access_token: str) -> str:
    """读取飞书知识库文档"""
    url = f"https://open.feishu.cn/open-apis/wiki/v2/spaces/{space_id}/nodes/{node_token}"
    headers = {"Authorization": f"Bearer {access_token}"}
    
    response = requests.get(url, headers=headers)
    data = response.json()
    
    # 获取文档 token，再用文档 API 读取
    doc_token = data["data"]["node"]["obj_token"]
    return get_feishu_doc(doc_token, access_token)
```

### 读取多维表格

```python
def get_bitable_records(app_token: str, table_id: str, access_token: str) -> list:
    """读取多维表格所有记录"""
    url = f"https://open.feishu.cn/open-apis/bitable/v1/apps/{app_token}/tables/{table_id}/records"
    headers = {"Authorization": f"Bearer {access_token}"}
    params = {"page_size": 100}
    
    all_records = []
    page_token = None
    
    while True:
        if page_token:
            params["page_token"] = page_token
        
        response = requests.get(url, headers=headers, params=params)
        data = response.json()
        
        all_records.extend(data["data"]["items"])
        
        if not data["data"].get("has_more"):
            break
        page_token = data["data"]["page_token"]
    
    return all_records
```

## 使用流程

### 工作流 A：文档→创作素材

```
1. 提供飞书文档链接
2. 自动提取文档 token
3. 调用 API 读取全文内容
4. 将内容结构化为创作素材（标题/要点/数据/引用）
5. 生成可直接写作的素材包
```

### 工作流 B：知识库→内容日历

```
1. 读取飞书知识库文章列表
2. 分析内容主题分布
3. 识别可改编为公众号/小红书的内容
4. 生成内容改编计划和优先级排序
```

### 工作流 C：多维表格→数据报告

```
1. 读取多维表格记录
2. 数据清洗和分类
3. 生成数据可视化方案
4. 输出可发布的数据分析文章
```

## 内容转化模板

### 飞书文档 → 公众号文章

```
输入：飞书文档原文
处理步骤：
1. 提取核心论点（3-5条）
2. 识别可作为金句的段落
3. 补充案例和数字（若原文缺失）
4. 按公众号结构重新组织
5. 应用写作风格 Skill 转换语气
输出：可发布的公众号文章
```

### 飞书文档 → 小绿书笔记

```
输入：飞书文档原文
处理步骤：
1. 提取5-9个独立知识点
2. 每个知识点压缩为50字以内
3. 设计首图钩子标题
4. 生成竖版图文内容
输出：可直接发布的小绿书笔记内容
```

## 常见问题排查

| 问题 | 可能原因 | 解决方案 |
|------|----------|----------|
| 401 未授权 | Token 过期或无效 | 重新获取 access_token |
| 403 无权限 | 应用未申请对应权限 | 在开放平台补充申请权限 |
| 404 文档不存在 | token 解析错误 | 检查文档 URL 提取的 token |
| 内容为空 | 文档使用了特殊块 | 尝试 blocks API 分块读取 |

## 参考资源

- `references/feishu-api-guide.md`：飞书 API 完整使用指南
- `scripts/feishu_reader.py`：飞书内容读取脚本
- `scripts/feishu_to_article.py`：飞书文档转文章脚本
