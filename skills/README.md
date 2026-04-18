# skills

| 路径 / 文件 | 职责类型 | 依赖关系 |
| --- | --- | --- |
| `prd_architect.py` | Logic（OpenClaw，中文） | `pydantic` |
| `logic-bridge-protocol/` | **ClawHub 英文 Skill 包**（`SKILL.md` + `protocol.py`） | `pydantic`，见包内 `requirements.txt` |

运行前请安装：`pip install pydantic`。

### ClawHub 上传

将目录 `logic-bridge-protocol/` 整体打包上传（内含 `SKILL.md`、`protocol.py`、`requirements.txt`）。规范见 [ClawHub skill-format](https://github.com/openclaw/clawhub/blob/main/docs/skill-format.md)。
