# Academic Clarity

供 Codex 修订中英文学术论文的 Skill。以 Williams 和 Bizup 的读者导向写作方法为基础，改善句间衔接、重音和表达，同时保留术语、引文、证据强度和法律限定条件。

## 原版文件

以下三个文件来自 2026 年 12 月 1 日交付的 `academic-clarity.zip`，迁移未改动其内容。

| 文件 | 用途 |
| --- | --- |
| [academic-clarity/SKILL.md](academic-clarity/SKILL.md) | 完整写作规则、修订范围与法律语义核对 |
| [academic-clarity/agents/openai.yaml](academic-clarity/agents/openai.yaml) | Skill 界面和默认调用提示 |
| [academic-clarity/references/notes.md](academic-clarity/references/notes.md) | 理论来源、对应页码、中英文写作示例 |

原版参考资料是读书指引和出版方或机构的链接，不包含教材全文。仓库外层的 README、版本记录、校验清单和 Git 设置是迁移时新增的，不属于写作规则。

## 安装到 Codex：同一台电脑上的各项目均可使用

先确认已安装 Git。仓库可公开读取，通过 HTTPS 克隆无需 GitHub 登录。请在运行 Codex 的电脑上执行。

```bash
(
  set -eu
  target="$HOME/.agents/skills/academic-clarity"
  if [ -e "$target" ] || [ -L "$target" ]; then
    printf '%s\n' "已存在：$target。请先比较并备份旧版本，不要覆盖。" >&2
    exit 1
  fi
  tmp="$(mktemp -d)"
  trap 'rm -rf -- "$tmp"' EXIT
  git clone --branch v1.0.0 --single-branch \
    https://github.com/Emmanuel-Chan97/academic-clarity.git "$tmp/checkout"
  mkdir -p "$HOME/.agents/skills"
  cp -R "$tmp/checkout/academic-clarity" "$target"
)
```

如只想在一个项目里使用，把完整的 `academic-clarity/` 目录复制到该 Git 项目的 `.agents/skills/`，不要只复制 `SKILL.md`。如果原项目已有一份同名 Skill，优先保留原副本并比较内容，避免两份同时出现在选择器里。更换电脑或执行环境时需要在对应环境安装。

## 调用和验证

在 Codex 打开新会话，输入 `$` 选择 **Academic Clarity**，或直接用：

```text
$academic-clarity 只做句级润色。保留引文、定义、论证结构和法律限定语。
```

如果列表未更新，重启 Codex。若想检查跨项目发现，请分别在两个没有同名仓库级 Skill 的项目中打开 Codex，再通过选择器检查。原始 Skill 没有额外脚本或工具依赖。[OpenAI：Codex 如何扫描和调用 Skills](https://learn.chatgpt.com/docs/build-skills)

在仓库根目录验证原版三份文件的 SHA-256：

```bash
# macOS
shasum -a 256 -c SHA256SUMS
# Linux
sha256sum -c SHA256SUMS
```

## 版本管理

`v1.0.0` 为原版迁移基线。后续变更在 Git 中提交，并更新 [CHANGELOG.md](CHANGELOG.md)。发布前核对写作规则及引用文件，更新校验清单并测试 Skill 发现和调用。用新标签发布，不移动现有标签。安装或复现指定版本时，检出对应标签。
