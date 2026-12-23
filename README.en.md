[中文](README.md) · **English**

# DingTalk AI Table · Python tools

Before importing a spreadsheet, check which columns exist, how they are typed and which values a choice field accepts. Run either script directly or use the entire [dingtalk-ai-table](dingtalk-ai-table/SKILL.md) folder as an Agent Skill.

| Task | Start here |
| --- | --- |
| Inspect fields, read and write records, or upload attachments | [API client](dingtalk-ai-table/scripts/dingtalk_api_client.py) |
| Infer Excel column types, compare fields and add records in batches | [Excel importer](dingtalk-ai-table/scripts/smart_import.py) |
| Document fields, formulas and views, or write a Python node for a DingTalk workflow | Two separate skills in [Lucas Skills](https://github.com/LucasGuoo/skills/blob/main/README.en.md) |

## Inspect a field offline

Start in the repository root with a Python virtual environment active. On Windows, if only `py` is available, use `py -X utf8` in place of `python`.

```sh
python -m pip install "requests>=2.31.0"
cd dingtalk-ai-table/scripts
python dingtalk_api_client.py show_fields --help
```

Start Python in the current `scripts` directory and paste the example below. A mock response replaces the network request. No credentials or remote table access are needed.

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

The last two lines show `Tasks 1` and the details of a single field. The `Priority` field accepts one of two choices, `High` or `Low`. The client prints field labels in Chinese.

## Read a test table

Exit Python and stay in `scripts`. Give your internal DingTalk app the required read permissions and confirm that the operator can access the test table. Supply the Client ID and Client Secret through the local environment variables `DINGTALK_APP_KEY` and `DINGTALK_APP_SECRET`. Keep credentials out of shell history, chat and Git.

Replace the three placeholders with the base ID, the sheet ID or name, and the operator’s unionId. This command reads fields from DingTalk.

```sh
python dingtalk_api_client.py show_fields --base-id BASE_ID --sheet-name SHEET_ID --operator-id UNION_ID
```

## Preview an Excel import

Use a redacted `demo.xlsx` and the same test table parameters to inspect column names and inferred types.

```sh
python -m pip install "pandas>=2.0.0" "openpyxl>=3.1.0" "tqdm>=4.65.0"
python smart_import.py --base-id BASE_ID --sheet-name SHEET_ID --operator-id UNION_ID --excel-file demo.xlsx --dry-run
```

- `--dry-run` reads remote fields and may look up users for personnel columns. Keep the output private as it includes sample values.
- Without `--dry-run`, the importer may create fields, upload attachments and add records. Running it twice can duplicate records. Check the target, backup and write permissions before proceeding.
- `test_attachment_upload.py` makes real API calls and can create records. Use the mock example above for offline testing.

Further reading in Chinese · [Field types](dingtalk-ai-table/references/field_types.md) · [Import guide](dingtalk-ai-table/references/smart_import_guide.md) · [Error codes](dingtalk-ai-table/references/error_codes.md)
