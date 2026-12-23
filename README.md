**中文** · [English](README.en.md)

# 钉钉 AI 表格 · Python 工具

导入一份 Excel 之前，先看看目标表有哪些列、各列是什么类型、单选字段允许填哪些值。这个仓库提供两个可以直接运行的脚本，也可以把整个 [dingtalk-ai-table](dingtalk-ai-table/SKILL.md) 目录作为 Agent Skill 使用。

| 需要做什么 | 从这里开始 |
| --- | --- |
| 查表结构、读写记录或上传附件 | [API 客户端](dingtalk-ai-table/scripts/dingtalk_api_client.py) |
| 推断 Excel 列类型、比对字段、批量新增记录 | [Excel 导入工具](dingtalk-ai-table/scripts/smart_import.py) |
| 整理字段、公式和视图清单，或编写钉钉自动化流的 Python 节点 | [Lucas Skills](https://github.com/LucasGuoo/skills#自动化) 中两个独立的技能 |

## 先离线看一次字段

从仓库根目录开始，建议在 Python 虚拟环境中运行。Windows 上如果只有 `py`，可以用 `py -X utf8` 替代下文的 `python`。

```sh
python -m pip install "requests>=2.31.0"
cd dingtalk-ai-table/scripts
python dingtalk_api_client.py show_fields --help
```

在当前 `scripts` 目录启动 Python，粘贴下面的示例。它用一份虚构的响应代替网络请求，无需凭证，也不会读写远端表格。

```python
from unittest.mock import Mock
from dingtalk_api_client import DingTalkAIClient

client = DingTalkAIClient("demo", "demo")
client._request = Mock(return_value={
    "value": [{"id": "f1", "name": "Priority", "type": "singleSelect",
               "property": {"choices": [{"name": "High"}, {"name": "Low"}]}}]
})
result = client.show_fields("demo", "Tasks", "demo")
print(result["sheet_name"], result["total_fields"])
print(result["fields"][0])
```

最后两行会显示 `Tasks 1` 和一个字段的详情。可以看到 `Priority` 是单选字段，选项为 `High` 和 `Low`。

## 读取自己的测试表

退出 Python，留在 `scripts` 目录。给企业内部应用开通所需读取权限，确认操作人能访问测试表。通过本机环境变量 `DINGTALK_APP_KEY` 和 `DINGTALK_APP_SECRET` 提供应用的 Client ID 和 Client Secret，避免把凭证贴到命令行、聊天或仓库里。

将下面三个占位符换成 AI 表格 ID、数据表 ID 或名称、操作人的 unionId。此命令会联网读取字段。

```sh
python dingtalk_api_client.py show_fields --base-id BASE_ID --sheet-name SHEET_ID --operator-id UNION_ID
```

## 预演 Excel 导入

先用一份脱敏的 `demo.xlsx` 验证列名和字段类型。沿用上面的测试表参数。

```sh
python -m pip install "pandas>=2.0.0" "openpyxl>=3.1.0" "tqdm>=4.65.0"
python smart_import.py --base-id BASE_ID --sheet-name SHEET_ID --operator-id UNION_ID --excel-file demo.xlsx --dry-run
```

- `--dry-run` 会读取远端字段，遇到人员列时还可能查询通讯录。它会打印样本值，请在本地查看输出。
- 去掉 `--dry-run` 后，脚本可能创建字段、上传附件并新增记录。重复导入可能产生重复记录。正式操作前先核对目标表、备份和写入权限。
- `test_attachment_upload.py` 会实际调用接口，可能创建记录。离线试用只需上面的模拟示例。

[字段类型](dingtalk-ai-table/references/field_types.md) · [导入指南](dingtalk-ai-table/references/smart_import_guide.md) · [错误排查](dingtalk-ai-table/references/error_codes.md)
